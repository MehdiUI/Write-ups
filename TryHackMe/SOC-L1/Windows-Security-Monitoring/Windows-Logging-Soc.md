# Windows Logging for SOC — Windows Security Monitoring (TryHackMe)

**Catégorie :** Blue Team / SOC / Windows Security Monitoring  
**Date de complétion :** 08/12/2026  
**Lien :** https://tryhackme.com/room/windowsloggingforsoc  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Cette room est une immersion dans le **quotidien de l'analyste SOC sur Windows** : apprendre à lire les **EVTX**, à filtrer les **Event IDs** critiques, et à **reconstruire une intrusion** à partir des traces laissées à chaque étape. Le scénario suivi est une attaque simulée : **password spraying → RDP → création d'un compte backdoor → persistance → beaconing C2 → exécution de commandes PowerShell**. L'objectif final n'est pas de connaître des IDs par cœur, mais de savoir **corréler** des événements dispersés dans des sources différentes pour raconter une histoire cohérente.

---

## 🧠 Ce que j'ai appris

### Les logs Windows : matière première du SOC

Tout ce qui se passe sur un système Windows — connexion, lancement de programme, création de fichier, modification du registre — peut être **journalisé**. Le support est le fichier **EVTX**, lisible via **Event Viewer** (`eventvwr`).

**Hiérarchie des sources :**
- **Security** — la plus précieuse pour le SOC : authentification, changements de comptes, accès aux objets.
- **System** — événements OS (services, pilotes, arrêts).
- **Application** — événements applicatifs.
- **Sysmon** (si installé) — sous `Applications and Services → Microsoft → Windows → Sysmon → Operational` : télémétrie avancée (processus, fichiers, réseau, registre).

**Limite fondamentale** : les logs par défaut sont **bruités et incomplets**. `4688` (création de processus) existe mais sans ligne de commande tant que l'audit n'est pas activé. C'est précisément **pour cela que Sysmon est devenu le standard de facto** pour la surveillance avancée.

### L'authentification : 4624 et 4625

C'est **le point d'entrée** de toute investigation. Deux Event IDs structurent le triage :

| Event ID | Signification | Ce qu'on y cherche |
|---|---|---|
| **4625** | Échec de connexion | **Password spraying** ou brute-force : rafale d'échecs, usernames variés, IP source inhabituelle |
| **4624** | Connexion réussie | **Point d'entrée** : quel compte, depuis quelle IP, **quel type de logon** |

**Le champ décisif : `Logon Type`.** Dans le scénario de la room, l'attaquant se connecte en **RDP**, ce qui correspond au **Logon Type 10** (Interactive Remote). Un Type 3 (Network) précède souvent le Type 10 quand NLA est activé[reference:0].

**Démarche appliquée** : filtrer sur `4625` → identifier l'IP qui concentre les échecs → basculer sur `4624` au **timestamp exact** de la réussite → noter le **Logon ID** pour corréler toutes les actions suivantes de la session.

**Nuance importante** : les walkthroughs de la room qualifient précisément l'attaque de **password spraying** (plusieurs usernames, quelques tentatives chacun) plutôt que de brute-force sur un seul compte[reference:1].

### La gestion des comptes : détecter le backdoor

Une fois l'accès obtenu, l'attaquant crée souvent un **compte de persistance**. Les Event IDs à surveiller :

| Event ID | Action |
|---|---|
| **4720** | Compte utilisateur créé |
| **4732** | Membre ajouté à un groupe de sécurité |
| 4722 / 4738 | Compte activé / modifié |
| 4725 / 4726 | Compte désactivé / supprimé |

**Méthode** : repérer le **Logon ID de la session malveillante** (obtenu via 4624), puis filtrer les événements `4720` et `4732` sur ce même Logon ID. Dans la room, l'attaquant crée le compte **`svc_sysrestore`** (nom qui imite un service légitime) et l'ajoute à **Backup Operators** et **Remote Desktop Users** — deux groupes à privilèges, typiques d'une élévation discrète[reference:2].

**Signal fort** : un compte créé **hors heures ouvrées**, avec un nom qui **imite un service système**, et ajouté immédiatement à un groupe privilégié → escalade quasi certaine.

### La surveillance des processus : Sysmon Event ID 1

`4688` (Security Log) est **trop pauvre** : il donne le nom du processus, mais rarement la ligne de commande complète et jamais les hashes. **Sysmon Event ID 1** fournit tout le contexte nécessaire :

- **Image** (chemin complet de l'exécutable)
- **CommandLine** (arguments exacts)
- **ParentImage / ParentCommandLine** (chaîne d'exécution)
- **Hashes** (SHA256, MD5, IMPHASH)
- **User** et **LogonId**

**Démarche** : filtrer sur `Event ID 1`, trier par timestamp, et **remonter l'arbre des processus** pour identifier le **point de départ** de l'exécution malveillante. Dans le scénario, Sarah utilise **Google Chrome**, télécharge `ckjg.exe` dans son dossier `Downloads`, puis ce binaire crée un fichier de persistance dans le dossier **Startup**.

### Fichiers, registre et réseau : Sysmon Events 11, 13, 3 et 22

Sysmon étend la visibilité bien au-delà des processus :

| Event ID | Ce qu'il capture | Usage défensif |
|---|---|---|
| **11** | Création de fichier | Détecter le **dépôt de malware**, la **persistance** (Startup), les **web shells** |
| **13** | Modification du registre | Détecter la persistance via **Run keys**, les altérations de configuration |
| **3** | Connexion réseau | Identifier le **C2** (IP:Port), le **beaconing** |
| **22** | Requête DNS | Corréler une connexion avec le **domaine** résolu |

**Scénario reconstitué** : le binaire `ckjg.exe` crée `DeleteApp.url` dans le dossier **Startup** (`Event ID 11`) → ce fichier assure la persistance → le malware établit une connexion vers **`193.46.217.4:7777`** (`Event ID 3`) → la requête DNS associée (`Event ID 22`) résout le domaine **`hkfasfsafg.click`**. La chaîne **fichier → persistance → réseau → DNS** est ainsi documentée de bout en bout.

### PowerShell : l'angle mort… et sa solution

PowerShell est un vecteur privilégié pour les attaquants ("living off the land"), mais son activité laisse des traces exploitables :

- **Script Block Logging** — journalise le **contenu** des scripts exécutés.
- **Module Logging** — journalise les cmdlets utilisées.
- **Transcription** — enregistre l'intégralité de la session.
- **PSReadLine History** — fichier `ConsoleHost_history.txt` dans le profil utilisateur : **l'historique des commandes tapées**, y compris celles qui ne sont pas dans les logs d'événements.

**Démarche** : localiser le fichier `ConsoleHost_history.txt` pour chaque utilisateur, lire les commandes dans l'ordre chronologique, et repérer les **commandes de découverte** (`Get-ComputerInfo`, `whoami`, `ipconfig`) qui précèdent une action malveillante. Dans la room, la première commande exécutée par l'Administrateur est **`Get-ComputerInfo`**, et un flag (`THM{it_was_me!}`) est caché dans l'historique d'un autre utilisateur local[reference:3].

---

## 🛠️ Ce que j'ai manipulé

L'ensemble des exercices a été réalisé dans **Event Viewer** (`eventvwr`) sur les fichiers EVTX fournis sur le Bureau de la VM.

- **`Practice-Security.evtx`** — investigation de la chaîne d'authentification et de gestion des comptes :
  - Filtre `4625` → identification de l'IP de **password spraying** **`10.10.53.248`**[reference:4].
  - Filtre `4624` au timestamp de réussite → compte compromis : **`Administrator`**.
  - Filtre `4624` + `Logon Type 10` → **Logon ID de la session RDP malveillante : `0x183C36D`**[reference:5].
  - Filtre `4720` après ce timestamp → compte backdoor créé : **`svc_sysrestore`**.
  - Filtre `4732` → groupes ajoutés : **Backup Operators** et **Remote Desktop Users**.
  - Vérification de **cohérence du Logon ID** entre la session RDP et les actions de gestion de comptes.
- **`Practice-Sysmon.evtx`** — investigation de la chaîne processus → fichier → réseau :
  - **Event ID 1** → navigateur utilisé par Sarah : **Google Chrome**.
  - **Event ID 11** (création de fichier) → fichier téléchargé : **`C:\Users\sarah.miller\Downloads\ckjg.exe`**.
  - **Event ID 11** (Startup) → fichier de persistance : **`...\Startup\DeleteApp.url`**.
  - **Event ID 3** (connexion réseau) → **C2 : `193.46.217.4:7777`**.
  - **Event ID 22** (DNS) → domaine associé : **`hkfasfsafg.click`**[reference:6].
- **PowerShell History** — lecture du fichier `ConsoleHost_history.txt` :
  - Première commande de l'Administrateur : **`Get-ComputerInfo`**.
  - Date d'exécution : **May 18, 2025**.
  - Flag extrait de l'historique d'un autre utilisateur local : **`THM{it_was_me!}`**.

---

## 📌 Ce que ça m'apporte pour un SOC

- **Réflexe « quel Event ID pour quelle question ? »** : face à une alerte Windows, je sais immédiatement **quel filtre appliquer** — `4625` pour un password spraying, `4624` + Logon Type pour un point d'entrée, `4720`/`4732` pour un backdoor, `Sysmon 1` pour un processus suspect, `11`/`3`/`22` pour la persistance et le C2.
- **Corrélation par Logon ID** : je maîtrise le **fil rouge** de toute investigation Windows — le **Logon ID** relie la connexion initiale (`4624`) à **toutes les actions** de la session (création de compte, processus, fichiers). Sans cette corrélation, les événements restent des pièces isolées.
- **Chaîne d'attaque reconstituée de bout en bout** : je peux raconter une intrusion complète — **password spraying → RDP → backdoor → persistance Startup → C2 → DNS** — en citant l'Event ID et le champ exact qui prouve chaque étape.
- **Sysmon plutôt que 4688** : je comprends pourquoi **Sysmon Event ID 1** est supérieur au `4688` par défaut (ligne de commande, parent, hashes) et pourquoi tout SOC mature le déploie.
- **Angle mort PowerShell** : je sais que `ConsoleHost_history.txt` peut contenir des commandes **absentes des journaux d'événements**, et qu'il faut le consulter **systématiquement** lors d'une investigation sur un poste compromis.
- **Valeur pour un employeur** : cette room démontre que je sais **investiguer un poste Windows** avec méthode — filtrer, corréler, remonter une chaîne d'attaque, et produire une conclusion argumentée avec les preuves exactes (Event ID, champ, timestamp). C'est le cœur du métier d'analyste SOC N1/N2 en environnement Windows.

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié