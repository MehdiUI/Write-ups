# Windows Threat Detection 3 — Windows Security Monitoring (TryHackMe)

**Catégorie :** Blue Team / SOC / Windows Security Monitoring  
**Date de complétion :** 09/12/2026  
**Lien :** https://tryhackme.com/room/windowsthreatdetection3  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Cette room termine le parcours **Windows Threat Detection** en couvrant les phases qui suivent l'accès initial et la reconnaissance : **Command and Control (C2)**, **Persistance** et **Impact**. L'idée directrice : un attaquant qui a compromis un hôte ne s'arrête pas là — il cherche à **maintenir son accès**, à **piloter la machine à distance**, et potentiellement à **causer un impact destructeur** (ransomware). L'objectif est de savoir **reconstruire ces phases** à partir des journaux Windows (Security, System) et de **Sysmon**, en corrélant les signaux pour identifier **comment** l'attaquant a maintenu son emprise.

La room s'appuie sur plusieurs exports EVTX (`Task 2/Sysmon.evtx`, `Task 3/Security.evtx`, `Task 4/Security (All Time).evtx` + `Sysmon (After Reboot).evtx`, `Task 5/*.evtx`) et se termine par des exercices pratiques avec des **samples d'entraînement** (Troy, Odin, Kitten).

---

## 🧠 Ce que j'ai appris

### Command and Control (C2) : garder le contact

Une fois l'accès obtenu, l'attaquant doit **maintenir une communication** avec la machine compromise — c'est la tactique **C2 (TA0011)**  . La room suit un scénario concret : un utilisateur télécharge une archive suspecte, l'extrait, exécute un fichier et ce fichier créer un autre fichier dans un endroit souvent inattendu pour le cacher.

**Méthodologie d'investigation Sysmon :**
1. **Event ID 11 (FileCreate)** — repérer le fichier téléchargé dans `Downloads`. L'entrée `:Zone.Identifier` est la **Mark of the Web** appliquée par le navigateur : elle confirme que le fichier vient d'Internet .
2. **Event ID 1 (ProcessCreate)** — identifier la commande qui **télécharge et lance** le fichier. Le champ `CommandLine` révèle l'URL source, et le champ `Image` du processus suivant confirme que le fichier a bien été exécuté .
3. **Event ID 22 (DNS Query)** — trouver la requête DNS émise par le processus malveillant. `QueryName` donne le **domaine C2** ; `QueryStatus` et `QueryResults` documentent la tentative même en cas d'échec.

**Résultats du scénario :** l'archive téléchargée est **`URGENT!.zip`** ; le fichier malveillant est stocké dans **`C:\Users\Administrator\AppData\Roaming\update.exe`** ; et le domaine C2 est **`route.m365officesync.workers.dev`** .

**Leçon défensive** : le C2 ne se détecte pas par une signature statique, mais par la **chaîne logique** — fichier téléchargé → processus lancé → requête DNS. Chaque artefact pris isolément peut être bénin ; c'est leur **enchaînement** qui constitue la preuve.

### Persistance : les cinq méthodes de la room

La room détaille **cinq mécanismes de persistance**, chacun avec sa signature dans les logs :

| Mécanisme | Event ID | Ce qu'on cherche |
|---|---|---|
| **Compte backdoor** | `4720` (création) + `4732` (ajout à un groupe) | Un compte inconnu créé puis ajouté à un groupe privilégié (Administrators, RDP Users)  |
| **Service malveillant** | `4697` (Security) ou `7045` (System) | `Service File Name` pointant vers un binaire suspect  |
| **Tâche planifiée** | `4698` | `Task Content` (XML) contenant `Actions → Exec → Command` vers le binaire malveillant  |
| **Dossier Startup** | Sysmon `11` (création de fichier) + `1` (exécution) | Fichier déposé dans `Startup` (utilisateur ou `ProgramData` pour « all users ») puis exécuté au logon  |
| **Clé Run** | Sysmon `13` (modification du registre) | `TargetObject` sous `Software\Microsoft\Windows\CurrentVersion\Run` pointant vers un exécutable  |

**Scénario de la room — compte backdoor :** après **6 échecs de connexion** (`4625`), une connexion réussie (`4624`) précède la création d'un compte nommé **`support`**, ajouté au groupe **Administrators** (`4732`) . La corrélation se fait par **SID** : le SID du nouveau compte (dans `4720`) est retrouvé dans le champ `Member → Security ID` de l'événement `4732`, ce qui **relie la création à l'ajout au groupe** .

**Scénario — service et tâche :** un service nommé **`Data Protection Service`** est créé (`4697`) avec un `Service File Name` pointant vers un binaire malveillant ; une tâche planifiée nommée **`AmazonSync`** est créée (`4698`) avec une action vers un exécutable  .

**Scénario — Startup et Run keys :**
- **Odin** : un script `.cmd` est déposé dans le dossier **Startup** de l'utilisateur, puis exécuté au logon. Sysmon `11` capture la création du fichier, Sysmon `1` capture l'exécution par `cmd.exe`, et `ParentImage` révèle le processus parent .
- **Kitten** : une valeur est ajoutée dans la clé **Run** de l'utilisateur (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`). Sysmon `13` capture la modification avec `TargetObject` et `Details` ; le nom de la valeur est le **dernier composant** après `Run\` .

**Point clé pour le SOC** : la persistance laisse **toujours** une trace — soit une création d'objet (compte, service, tâche, fichier), soit une modification de configuration (registre, Startup). Le travail consiste à **savoir où chercher** et à **corréler** l'événement de configuration avec l'événement d'exécution ultérieur.

### Impact : la menace ransomware

La room se conclut sur une question de fond : **quelle est la plus grande menace pour la plupart des réseaux Windows d'entreprise ?** La réponse est **le ransomware** . Le scénario évoque l'impact réel — hôpitaux paralysés, centaines de milliers de patients affectés, serveurs chiffrés, notes de rançon imprimées automatiquement sur toutes les imprimantes du réseau .

**Leçon défensive** : le ransomware n'est pas un événement isolé — il **arrive à la fin** d'une chaîne qui a commencé par un accès initial, s'est poursuivie par de la persistance et du mouvement latéral. **Détecter tôt** (C2, persistance) est la meilleure défense contre l'impact final.

---

## 🛠️ Ce que j'ai manipulé

L'ensemble des investigations a été mené en **PowerShell** (`Get-WinEvent`) et dans **Event Viewer** sur les exports EVTX situés dans `C:\Users\Administrator\Desktop\Practice\`.

- **Task 2 — Command and Control** :
  - `Get-WinEvent -Path "$p\Task 2\Sysmon.evtx"` → comptage des Event IDs.
  - Filtre `Id -eq 11` → identification de l'archive téléchargée : **`URGENT!.zip`** (avec `:Zone.Identifier`).
  - Filtre `Id -eq 1` → commande de téléchargement/exécution → binaire stocké : **`C:\Users\Administrator\AppData\Roaming\update.exe`**.
  - Filtre `Id -eq 22` → domaine C2 : **`route.m365officesync.workers.dev`**.
- **Task 3 — Persistance (compte backdoor)** :
  - `Get-WinEvent -Path "$p\Task 3\Security.evtx"` → tri chronologique.
  - Filtre `Id -eq 4625` → **6 échecs** de connexion.
  - Filtre `Id -eq 4720` → compte créé : **`support`**.
  - Filtre `Id -eq 4732` → ajout au groupe **Administrators** (corrélation par **SID**).
- **Task 4 — Persistance (services et tâches)** :
  - `Get-WinEvent -Path "$p\Task 4\Security (All Time).evtx"` → filtre `Id -eq 4697` → service malveillant : **`Data Protection Service`**.
  - Filtre `Id -eq 4698` → tâche planifiée : **`AmazonSync`**.
  - `Get-WinEvent -Path "$p\Task 4\Sysmon (After Reboot).evtx"` → vérification de l'exécution **après redémarrage** (Sysmon `1`) pour confirmer la persistance effective.
- **Task 5 — Persistance (Startup et Run)** :
  - Filtre Sysmon `11` → création du script **`odin.cmd`** dans **Startup** ; Sysmon `1` → exécution par `cmd.exe`, avec `ParentImage` identifié.
  - Filtre Sysmon `13` → valeur **`Kitten`** ajoutée sous `...\CurrentVersion\Run`, avec `TargetObject` et `Details`.
- **Exercices pratiques (Troy, Odin, Kitten)** :
  - Exécution des samples avec le chemin récupéré dans les logs, puis soumission de la **ligne de commande parent** (pour Troy) ou du **nom de la valeur Run** (pour Kitten) pour obtenir les flags.

---

## 📌 Ce que ça m'apporte pour un SOC

- **Réflexe « C2 → Persistance → Impact »** : face à une alerte sur un poste Windows, je sais **où regarder** selon la phase suspectée — `Sysmon 1/3/22` pour le C2, `4720/4732/4697/4698/Sysmon 11/13` pour la persistance, et je comprends que ces signaux **précèdent** l'impact ransomware.
- **Corrélation par SID et par Logon ID** : je maîtrise les **deux fils rouges** de l'investigation Windows — le **SID** relie la création d'un compte à son ajout dans un groupe, et le **Logon ID** relie une session à toutes ses actions. Sans ces corrélations, les événements restent des pièces isolées.
- **Détection des cinq méthodes de persistance** : je connais la **signature exacte** de chaque mécanisme (compte, service, tâche, Startup, Run key) et je sais **quel Event ID** (Security ou Sysmon) ouvrir pour la trouver.
- **Lecture des exports EVTX en PowerShell** : je sais utiliser `Get-WinEvent -Path`, `Where-Object Id -eq`, et extraire les champs pertinents (`Image`, `CommandLine`, `TargetFilename`, `TargetObject`, `Details`, `QueryName`) — une compétence directement réutilisable en forensic.
- **Compréhension de la chaîne d'attaque complète** : cette trilogie (WT Detection 1 → 2 → 3) m'a fait traverser **toutes les phases** de la kill chain Windows — de l'accès initial à l'impact — et je peux désormais **situer une alerte** dans cette chaîne.
- **Valeur pour un employeur** : cette room démontre que je sais **investiguer une persistance** de bout en bout — identifier le mécanisme, corréler avec l'exécution, et documenter avec l'Event ID et le champ exact. C'est exactement ce qu'on attend d'un analyste SOC N1/N2 qui doit qualifier une alerte de persistance ou répondre à une suspicion de compromission persistante.

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié