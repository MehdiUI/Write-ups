# Log Analysis with SIEM — SIEM Triage for SOC (TryHackMe)

**Catégorie :** Blue Team / SOC / SIEM & Log Analysis  
**Date de complétion :** 11/12/2026  
**Lien :** https://tryhackme.com/room/loganalysiswithsiem  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Mettre en pratique l'analyse de logs dans **Splunk** sur trois environnements simulés — Windows (Sysmon + Event Logs), Linux (`auth.log`/`syslog`) et serveur web (Apache/Nginx) — en appliquant les trois bénéfices fondamentaux du SIEM : **centralisation**, **corrélation** et **analyse historique**. La room demande d'investiguer des connexions suspectes, des mécanismes de persistance (tâche planifiée Windows, cron/SSH Linux) et une attaque par brute force sur WordPress, en construisant des requêtes SPL et en extrayant les bons champs (`Image`, `Hashes`, `CommandLine`, `process`, `URI`).

---

## 🧠 Ce que j'ai appris

### Les trois piliers du SIEM en SOC

| Pilier | Définition | Ce que ça change en triage L1 |
|---|---|---|
| **Centralisation** | Rassembler les logs de toutes les sources (endpoints, réseau, cloud, IdP, apps) dans une console unique | Plus besoin de pivoter entre IPS, EDR et journaux système ; le contexte est déjà là |
| **Corrélation** | Relier des événements isolés pour reconstruire une narrative | Une alerte IDS de scan interne + un événement Sysmon de connexion sortante = un incident, pas deux alertes |
| **Analyse historique** | Interroger le passé pour repérer des patterns | Distinguer une anomalie bénigne d'une menace qui couve depuis des semaines |

La room illustre la centralisation par la comparaison **Ted (avec SIEM)** vs **Emily (sans)** : Ted corrèle IPS + endpoint en une requête, Emily doit se connecter à chaque système.

### Les sources de logs et leur valeur

| Source | Ce qu'elle apporte | Cas d'usage L1 |
|---|---|---|
| **Host-based** (Windows/Linux) | Contexte processus, utilisateurs, fichiers | Presque toutes les attaques touchent un endpoint |
| **Network-based** (firewall, IDS/IPS) | Flux, mouvement latéral, exfiltration | Corrélation avec les alertes endpoint |
| **Web-based** (Apache/Nginx) | Requêtes HTTP, chemins URI, User-Agent | Brute force, scanning, exploitation, web shells |

**Piège temporel** : les logs arrivent en fuseaux mixtes (UTC, local, parfois sans TZ). Toujours vérifier la **normalisation temporelle** du SIEM avant de conclure sur une chronologie.

**Normalisation** : les formats natifs (JSON, XML, texte brut) sont convertis en un schéma commun, ce qui permet de rechercher `process=sshd` de la même manière sur Linux et sur un équipement réseau.

### Windows : Sysmon et Event Logs

- **Sysmon Event ID 1 (Process Create)** : processus, ligne de commande, parent, hashes. Indispensable pour détecter un PowerShell encodé (`-EncodedCommand`) lancé depuis un parent suspect.
- **Sysmon Event ID 3 (Network Connection)** : attribue une connexion sortante à un processus précis (`Image`, `SourceIp`, `DestinationIp`, `DestinationPort`). C'est le pont entre un événement endpoint et une IP de Threat Intel.
- **Security Log** : `4720` (création de compte), `4688` (création de processus avec ligne de commande), `4698` (création de tâche planifiée).

### Linux : `auth.log` et persistance

- `auth.log` trace les connexions SSH, les `sudo`/`su`, les échecs d'authentification.
- Un pattern classique : une série d'échecs SSH suivie d'un succès, puis d'une élévation de privilèges (`sudo`/`su`) et d'une création de compte (`useradd`) — la chaîne complète d'une compromission.
- **Persistance** : rechercher `crontab`, `systemd` units, clés SSH ajoutées, ou un service configuré pour se reconnecter sur un port spécifique.

### Web : brute force WordPress

Sur un serveur web, une attaque par brute force se détecte par :
- Une concentration anormale de requêtes sur un même URI (`/wp-login.php`).
- Une IP source unique générant un volume élevé de `POST`.
- Un `User-Agent` caractéristique d'un outil automatisé (ex. `WPScan`).

La corrélation avec les logs d'authentification permet de confirmer si des identifiants ont été trouvés.

---

## 🛠️ Ce que j'ai manipulé

- **Splunk Web** : interface de recherche, index `task4` (Windows), `task5` (Linux), `task6` (web), avec la plage temporelle **All Time**.
- **SPL (Search Processing Language)** : requêtes de filtrage et de tri (`index=task4 ... | sort +_time`, `| table`, `| stats`).
- **Windows (Task 4)** :
  - Détection d'une connexion sortante suspecte vers `10.10.114.80:5678` initiée par `SharePoInt.exe` (typosquatting de `SharePoint.exe`).
  - Extraction du hash MD5 `770D14FFA142F09730B415506249E7D1` via le champ `Hashes`.
  - Identification d'une tâche planifiée de persistance nommée `Office365 Install`.
- **Linux (Task 5)** :
  - Détection d'une création de compte `remote-ssh` le `2025-08-12 09:52:57`.
  - Identification de l'utilisateur ayant escaladé à root avant cette action : `jack-brown`.
  - IP source de la connexion réussie : `10.14.94.82`, précédée de **4 échecs** d'authentification.
  - Port de persistance configuré : `7654`.
- **Web (Task 6)** :
  - URI le plus sollicité : `/wp-login.php`.
  - IP source de l'activité : `10.10.243.134`.
  - Classification : **Brute Force** ; outil utilisé : **WPScan**.

---

## 📌 Ce que ça m'apporte pour un SOC

- **Maîtrise du cycle d'investigation SIEM** : je sais partir d'une alerte brute, construire une requête SPL, extraire les champs pertinents (`Image`, `Hashes`, `CommandLine`, `process`, `URI`) et reconstruire une chaîne d'attaque complète.
- **Corrélation multi-source** : je peux relier un événement endpoint (Sysmon) à une alerte réseau (IDS) ou à un log web pour confirmer ou infirmer une hypothèse — la compétence centrale qui distingue un L1 qui « regarde des alertes » d'un L1 qui « enquête ».
- **Lecture de logs Windows et Linux** : je connais les Event IDs critiques (`1`, `3`, `4688`, `4720`) et les patterns Linux (échecs SSH → succès → `sudo` → `useradd`), et je sais les traduire en requêtes SPL.
- **Détection de persistance** : je sais repérer une tâche planifiée suspecte côté Windows (`Office365 Install`) et un mécanisme de reconnexion sur un port dédié côté Linux (port `7654`).
- **Analyse web ciblée** : je distingue un trafic web normal d'un brute force sur `/wp-login.php`, et je peux identifier l'outil utilisé (`WPScan`) à partir des patterns de requêtes.
- **Hygiène temporelle** : je vérifie systématiquement la normalisation des fuseaux horaires avant de tirer une conclusion chronologique — un piège fréquent qui fausse les timelines.
- **Vocabulaire SIEM** : centralisation, corrélation, normalisation, SPL, index, `EventCode`, `Image`, `Hashes` — employés correctement dans un rapport ou un échange avec un L2.

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié