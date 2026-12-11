# Boogeyman 3 — SOC Level 1 Capstone (TryHackMe)

**Catégorie :** Blue Team / SOC / DFIR & Threat Hunting  
**Lien :** https://tryhackme.com/room/boogeyman3  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)  
**Période de l'incident :** 29–30 août 2023  

---

## 🎯 Objectif de la room

**Boogeyman 3** est le troisième et dernier capstone du parcours SOC Level 1. Après les attaques successives contre les services Finance et RH, le groupe **Boogeyman** revient et cible cette fois directement le **CEO de Quick Logistics LLC, Evan Hutchinson**. L'investigation se déroule **entièrement dans Elastic SIEM (Kibana)**, à partir des logs `winlogbeat` et Sysmon, avec pour mission de reconstruire une **kill chain complète** : accès initial par phishing, exécution d'une DLL, persistance, évasion UAC, dumping de credentials, mouvement latéral, compromission du contrôleur de domaine (DCSync) et préparation d'un ransomware. C'est l'exercice de DFIR le plus abouti du parcours, centré sur la **corrélation de logs Windows** et la **cartographie MITRE ATT&CK**.

---

## 🧠 Ce que j'ai appris

### Le scénario et l'environnement

L'entreprise Quick Logistics a embauché un MSSP pour gérer son SOC, mais l'attaquant est déjà présent. Cette fois, il compromet le compte d'une employée (**Allie Sierra**, CFO) pour envoyer un email de spear-phishing crédible au CEO. La pièce jointe est un fichier **ISO** qui monte automatiquement comme un lecteur virtuel, contournant les protections Mark-of-the-Web. À l'intérieur se trouve une **HTML Application (HTA)** déguisée en PDF, exécutée par `mshta.exe`.

| Élément | Détail |
|---|---|
| Hôte initial | `WKSTN-0051` |
| Utilisateur cible | `evan.hutchinson` (CEO) |
| Plateforme d'analyse | Elastic Stack / Kibana |
| Sources de logs | `winlogbeat` + Sysmon (Event IDs 1, 3, 11, etc.) |
| Vecteur | ISO → HTA → `mshta.exe` |
| Fenêtre d'analyse | 29/08/2023 00:00 – 30/08/2023 23:30 |

---

### Task 2 — The Chaos Inside : le point de départ

La première étape consiste à filtrer les logs Kibana sur la fenêtre temporelle correcte (29–30 août 2023) et à rechercher le nom du fichier malveillant : `ProjectFinancialSummary_Q3.pdf.hta`. On identifie alors le processus qui l'a exécuté.

- **Processus parent** : `mshta.exe`
- **PID du processus initial** : **`6392`**
- **Utilisateur** : `evan.hutchinson`
- **Hôte** : `WKSTN-0051`

La ligne de commande complète est :
```
"C:\Windows\SysWOW64\mshta.exe" "D:\ProjectFinancialSummary_Q3.pdf.hta" {1E460BD7-F1C3-4B2E-88BF-4E770A288AF5}{1E460BD7-F1C3-4B2E-88BF-4E770A288AF5}
```
[reference:0]

Immédiatement après, le payload de **stage 1** tente d'implanter un fichier à un autre emplacement. La télémétrie Sysmon (Event ID 1) révèle l'utilisation de `xcopy.exe` :

```
"C:\Windows\System32\xcopy.exe" /s /i /e /h D:\review.dat C:\Users\EVAN~1.HUT\AppData\Local\Temp\review.dat
```
[reference:1][reference:2]

Ce fichier `review.dat` est en réalité une **DLL malveillante**. Il est ensuite exécuté par `rundll32.exe`, toujours depuis le lecteur monté `D:` :

```
"C:\Windows\System32\rundll32.exe" D:\review.dat,DllRegisterServer
```
[reference:3][reference:4]

---

### Persistance et Command & Control (C2)

Peu après, le payload utilise PowerShell pour créer une **tâche planifiée** nommée **`Review`**, qui exécute la DLL quotidiennement à **06:00** :

```powershell
$A = New-ScheduledTaskAction -Execute 'rundll32.exe' -Argument 'C:\Users\EVAN~1.HUT\AppData\Local\Temp\review.dat,DllRegisterServer';
$T = New-ScheduledTaskTrigger -Daily -At 06:00;
$S = New-ScheduledTaskSettingsSet;
$P = New-ScheduledTaskPrincipal $env:username;
$D = New-ScheduledTask -Action $A -Trigger $T -Principal $P -Settings $S;
Register-ScheduledTask Review -InputObject $D -Force;
```
[reference:5]

Dans le même temps, l'exécution de `rundll32.exe` génère une connexion réseau (Sysmon Event ID 3) vers l'infrastructure de l'attaquant :

- **C2 : `165.232.170.151:80`** (HTTP)
[reference:6][reference:7][reference:8]

---

### Élévation de privilèges (UAC Bypass)

L'attaquant constate qu'il dispose d'un accès administrateur local mais est bridé par l'UAC. Il utilise alors **`fodhelper.exe`**, un binaire Windows légitime qui s'auto-élève, pour contourner silencieusement le contrôle de compte utilisateur et obtenir des privilèges **SYSTEM**.
[reference:9][reference:10][reference:11]

---

### Dumping de credentials et mouvement latéral

Avec les privilèges élevés, l'attaquant télécharge **Mimikatz** depuis un dépôt GitHub. Il l'utilise pour extraire les secrets de la mémoire LSASS (`sekurlsa::logonpasswords`). Le premier compte compromis est **`itadmin`**, dont le hash NTLM est dumpé :

- **Hash NTLM (`itadmin`)** : `F84769D250EB95EB2D7D8B4A1C5613F2`
[reference:12][reference:13]

Grâce à ce hash, il effectue une attaque **Pass-the-Hash (PtH)** et accède au partage réseau `\\WKSTN-1327\ITFiles`. Il y trouve un script PowerShell, **`IT_Automation.ps1`**, qui contient des **identifiants en clair** :

- **`QUICKLOGISTICS\allan.smith`** : `Tr!ckyP@ssw0rd987`
[reference:14][reference:15]

Avec ces nouveaux identifiants, il se déplace latéralement vers **`WKSTN-1327`** via **WinRM** (`Invoke-Command`, processus `wsmprovhost.exe`). Sur cette machine, il relance Mimikatz et dump cette fois le hash NTLM du compte **`administrator`** local :

- **Hash NTLM (`administrator`)** : `00f80f2538dcb54e7adc715c0e7091ec`
[reference:16][reference:17]

---

### Compromission du contrôleur de domaine (DCSync)

Fort de ces privilèges, l'attaquant pivote vers le **contrôleur de domaine (DC01)** et lance une attaque **DCSync** avec Mimikatz. Cette technique abuse du protocole de réplication Active Directory pour extraire les hashes de comptes privilégiés sans exécuter de code sur le DC. Le compte de service **`backupda`** (sauvegarde du compte Domain Admin) est compromis.
[reference:18][reference:19][reference:20]

---

### Déploiement du ransomware

La chaîne se termine par le téléchargement et l'exécution d'un ransomware nommé **`ransomboogey.exe`**. Le payload est récupéré depuis l'URL suivante :

- **`hxxp[://]ff[.]sillytechninja[.]io/ransomboogey[.]exe`**
[reference:21][reference:22]

Le fichier est déposé sur la station du CEO, à l'emplacement :
`C:\Users\evan.hutchinson\ransomboogey.exe`
[reference:23]

---

## 🔗 La chaîne d'attaque complète

| # | Phase | Technique | MITRE ATT&CK |
|---|---|---|---|
| 1 | **Initial Access** | HTA déguisée en PDF, montée via ISO, exécutée par `mshta.exe` | **T1566.001** (Spearphishing Attachment) |
| 2 | **Stealth** | Faux PDF (HTA) masquant le vrai type de fichier | **T1036.008** (Masquerade File Type) |
| 3 | **Payload Implant** | `xcopy.exe` copie `review.dat` (DLL) vers `Temp` | **T1570** (Lateral Tool Transfer) |
| 4 | **Execution** | `rundll32.exe` exécute la DLL via `DllRegisterServer` | **T1218.011** (System Binary Proxy Execution: Rundll32) |
| 5 | **Persistence** | Tâche planifiée `Review` (quotidienne à 06:00) | **T1053.005** (Scheduled Task) |
| 6 | **Command & Control** | `rundll32` beacon vers `165.232.170.151:80` | **T1071.001** (Web Protocols) |
| 7 | **Privilege Escalation** | Contournement UAC via `fodhelper.exe` | **T1548.002** (Bypass User Account Control) |
| 8 | **Credential Access** | Mimikatz (`sekurlsa::logonpasswords`) → hash `itadmin` | **T1003** (OS Credential Dumping) |
| 9 | **Lateral Movement** | Pass-the-Hash avec le hash `itadmin` | **T1550.002** (Pass the Hash) |
| 10 | **Discovery** | Lecture de `IT_Automation.ps1` sur le partage `ITFiles` | **T1135** (Network Share Discovery) |
| 11 | **Lateral Movement** | `Invoke-Command` via WinRM vers `WKSTN-1327` | **T1021.006** (WinRM) |
| 12 | **Credential Access** | Mimikatz sur `WKSTN-1327` → hash `administrator` | **T1003** |
| 13 | **DC Compromise** | **DCSync** (Mimikatz) → compte `backupda` | **T1003.006** (DCSync) |
| 14 | **Impact** | Téléchargement de `ransomboogey.exe` | **T1486** (Data Encrypted for Impact) |

[reference:24][reference:25]

---

## 🧠 La logique de l'attaquant

Le groupe Boogeyman fait preuve d'une **grande sophistication** et d'une **patience tactique** :

1.  **BEC (Business Email Compromise)** : il compromet le compte d'une figure d'autorité (la CFO) pour envoyer un email crédible au CEO, maximisant les chances d'ouverture.
2.  **Contournement du Mark-of-the-Web** : l'utilisation d'un fichier **ISO** est astucieuse. Contrairement à un fichier ZIP ou Office, un ISO monté n'hérite pas toujours du flag MotW, ce qui permet à la charge HTA de s'exécuter sans avertissement de sécurité.
3.  **Living-off-the-Land (LOLBins)** : `mshta.exe`, `xcopy.exe`, `rundll32.exe`, `fodhelper.exe`, `powershell.exe` — tous sont des binaires Windows légitimes. L'attaquant ne dépose pas de malware classique, ce qui complique la détection.
4.  **Persistance discrète** : une tâche planifiée nommée sobrement `Review`, qui s'exécute une fois par jour à 06:00, se fond dans le bruit normal du système.
5.  **Escalade en plusieurs étapes** : chaque credential obtenu ouvre la porte au suivant (`itadmin` → `allan.smith` → `administrator` → `backupda`), jusqu'à la compromission totale du domaine.
6.  **DCSync plutôt que code sur le DC** : cette technique est extrêmement furtive car elle n'implique aucune exécution de code malveillant sur le contrôleur de domaine lui-même.

---

## 🛠️ Ce que j'ai manipulé

- **Elastic Stack / Kibana** : interface principale d'investigation. J'ai appris à définir une **plage temporelle absolue** (29–30 août 2023) et à configurer les colonnes pertinentes (`process.pid`, `process.parent.name`, `process.command_line`, `user.name`, `destination.ip`).
- **Recherche par KQL** : filtrage sur des noms de fichiers (`ProjectFinancialSummary_Q3.pdf.hta`, `review.dat`), des processus (`mshta.exe`, `fodhelper.exe`, `rundll32.exe`), des adresses IP et des hashes.
- **Sysmon** : exploitation des Event IDs **1** (création de processus), **3** (connexions réseau) et **11** (création de fichier) pour reconstruire la timeline.
- **Corrélation multi-hôtes** : suivi de l'attaquant depuis `WKSTN-0051` jusqu'à `WKSTN-1327` puis `DC01`, en identifiant les comptes et les hashes à chaque étape.

### Extraction d'IOC

| Type | Valeur |
|---|---|
| **Fichier (stage 1)** | `ProjectFinancialSummary_Q3.pdf.hta` |
| **Fichier (DLL)** | `review.dat` |
| **Chemin** | `C:\Users\EVAN~1.HUT\AppData\Local\Temp\review.dat` |
| **Tâche planifiée** | `Review` (quotidienne à 06:00) |
| **C2** | `165.232.170.151:80` |
| **URL ransomware** | `hxxp[://]ff[.]sillytechninja[.]io/ransomboogey[.]exe` |
| **Hash NTLM (itadmin)** | `F84769D250EB95EB2D7D8B4A1C5613F2` |
| **Hash NTLM (administrator)** | `00f80f2538dcb54e7adc715c0e7091ec` |

[reference:26]

---

## 📌 Ce que ça m'apporte pour un SOC

- **Investigation DFIR dans un SIEM** : c'est la compétence la plus directement transposable à un SOC de niveau 2. J'ai appris à naviguer dans Kibana, à construire des requêtes ciblées et à corréler des événements sur plusieurs hôtes pour reconstituer une kill chain complète.
- **Compréhension des techniques d'évasion** : je sais reconnaître un contournement de MotW via ISO, un UAC bypass avec `fodhelper.exe`, et l'utilisation de LOLBins pour masquer l'activité malveillante.
- **Détection de DCSync** : je comprends comment cette attaque se manifeste dans les logs (requêtes de réplication anormales vers le DC) et pourquoi elle est si dangereuse.
- **Cartographie MITRE ATT&CK** : je peux associer chaque étape de l'attaque à une technique précise (T1566.001, T1548.002, T1003.006, T1486, etc.) et expliquer la logique de l'attaquant.
- **Rédaction d'un rapport d'incident** : la room m'a entraîné à produire un récit structuré et exploitable, en extrayant les IOCs et en documentant la timeline.

---

## ✅ Statut

☑ Room terminée  
☑ Write-up publié

---
*Note : Les domaines et adresses IP sont présentés en clair pour la lisibilité, mais leur usage en SOC impose de les defang (ex. `165[.]232[.]170[.]151`) avant tout partage.*