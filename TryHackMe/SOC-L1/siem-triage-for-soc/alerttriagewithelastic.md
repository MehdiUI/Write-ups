# Alert Triage With Elastic — SIEM Triage for SOC (TryHackMe)

**Catégorie :** Blue Team / SOC / SIEM & Alert Triage  
**Date de complétion :** 11/12/2026  
**Lien :** https://tryhackme.com/room/alerttriagewithelastic  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Appliquer le workflow de **triage d'alertes** dans **Kibana** (Elastic Stack) sur une infrastructure compromise : un serveur **IIS** et un serveur **Windows** (`winserv2019.some.corp`). À partir d'une alerte de compromission, l'objectif est de **corréler** les logs web (`weblogs`), les journaux de sécurité Windows (Event ID 4624, 4720, 4732) et les événements **Sysmon** (Event ID 1 pour la création de processus) afin de reconstituer la chaîne d'attaque : exploitation ProxyLogon, obtention d'un accès, création d'un compte backdoor, ajout aux groupes privilégiés, exécution de commandes et préparation de l'exfiltration. La room est le pendant **Elastic** de la room *Alert Triage With Splunk*.

---

## 🧠 Ce que j'ai appris

### La corrélation multi-index : le cœur du triage Elastic

Contrairement à une recherche mono-source, le triage dans Kibana repose sur la capacité à **passer d'un index à l'autre** (`weblogs` → journaux Windows → Sysmon) en conservant le même fil d'Ariane : une **IP attaquante** (`203.0.113.55`) et un **timestamp** précis. Chaque requête doit répondre à une question et produire un **IOC** ou une **preuve** exploitable pour l'escalade.

La méthodologie appliquée :

1. **Délimiter le périmètre** : nombre total de logs (1467) et période couverte.
2. **Partir de l'alerte web** : identifier les requêtes malveillantes sur le serveur IIS.
3. **Pivoter vers l'hôte** : retrouver le logon administrateur, la création de compte, l'ajout aux groupes.
4. **Descendre au processus** : extraire les commandes exécutées via Sysmon.
5. **Reconstituer la timeline** : du POST initial à l'archive créée par `Rar.exe`.

### Phase 1 — Triage web (IIS) : détection de ProxyLogon

Le filtre de départ (`_index:weblogs`) révèle l'IP `203.0.113.55` et un `User-Agent` **`python-requests/2.25.1`** — signature d'un outil automatisé, pas d'un navigateur.

- **3 requêtes POST** vers `/ecp/proxyLogon.ecp` : tentative d'exploitation de la vulnérabilité **ProxyLogon** (CVE-2021-26855) sur Exchange.
- **20 logs** contenant le paramètre `cmd=` dans `url.path` : interaction avec un **web shell** déposé sur le serveur.
- La commande exécutée via `errorEE.aspx` à `2025-07-20 04:45:50` est **`hostname`** — commande de reconnaissance classique pour identifier l'hôte compromis.

**Verdict** : True Positive. L'exploitation web a réussi et un web shell est actif.

### Phase 2 — Activité de compte (Windows Security)

Le pivot vers `winlog.event_id:4624` (logon réussi) pour l'utilisateur `Administrator` sur `winserv2019.some.corp` donne :

- **`winlog.record_id` : 17166** — identifiant unique de l'événement de logon.
- L'IP source du logon est **`203.0.113.55`**, la même que celle des requêtes web : la compromission web a conduit à un accès direct à l'hôte.

Immédiatement après, un événement **4720** (création de compte) apparaît avec le nom **`svc_backup`** — un compte backdoor déguisé en service de sauvegarde.

### Phase 3 — Élévation de privilèges et exécution (Sysmon)

- Un événement **Sysmon Event ID 1** (Process Create) à `05:11:27.996` a le **PID 964** — point d'ancrage pour la suite de l'investigation.
- **`4732`** (ajout à un groupe local) : l'attaquant ajoute `svc_backup` au groupe **Administrators** et au groupe **Remote Desktop Users** via `net localgroup`.
- Les commandes exécutées incluent `whoami` et `whoami /priv` (découverte des privilèges) avant l'élévation.
- La commande **PowerShell** exécutée à `05:16:14.628` et l'archive créée par **`Rar.exe`** complètent la chaîne : l'attaquant prépare l'**exfiltration** des données.

### Les Event IDs clés en triage Windows

| Event ID | Signification | Usage en triage |
|---|---|---|
| **4624** | Logon réussi | Confirmer l'accès initial et l'IP source |
| **4720** | Création de compte | Détecter un compte backdoor |
| **4732** | Ajout à un groupe local | Détecter une élévation de privilèges |
| **Sysmon 1** | Process Create | Extraire la ligne de commande, le parent, le PID |

---

## 🛠️ Ce que j'ai manipulé

- **Kibana** : data view `Alert Triage With Elastic`, plage temporelle **Entire data range** (1467 logs), ajout de colonnes via le `+` à côté des champs (`client.ip`, `user.agent`, `http.request.method`, `url.path`, `winlog.record_id`, `process.pid`, `process.command_line`).
- **Requêtes KQL** (Kibana Query Language) :
  - `_index:weblogs and client.ip:203.0.113.55 and http.request.method:POST and url.path:"/ecp/proxyLogon.ecp"` → 3 POST.
  - `_index:weblogs and client.ip:203.0.113.55 and http.request.method:GET and errorEE.aspx` → 20 logs avec `cmd=`.
  - `@timestamp >= "2025-07-20T05:11:22" and winlog.event_id:4624 and winlog.event_data.TargetUserName:"Administrator"` → `record_id` 17166.
  - `@timestamp >= "2025-07-20T05:11:27.996" and winlog.event_id:1 and user.name:Administrator` → `process.pid` 964.
  - `winlog.event_id:4720` → création de `svc_backup`.
  - `winlog.event_id:4732` → ajout aux groupes `Administrators` et `Remote Desktop Users`.
  - `@timestamp:"2025-07-20T05:16:14.628"` → commande PowerShell exacte.
  - Recherche sur `Rar.exe` → nom de l'archive créée pour l'exfiltration.
- **Analyse multi-index** : corrélation entre `weblogs` (IIS), journaux de sécurité Windows et Sysmon pour reconstituer la chaîne complète.
- **Extraction d'IOC** : IP `203.0.113.55`, `User-Agent` `python-requests/2.25.1`, compte `svc_backup`, `record_id` 17166, `PID` 964.

---

## 📌 Ce que ça m'apporte pour un SOC

- **Triage Elastic opérationnel** : je sais configurer une data view, sélectionner la bonne plage temporelle, ajouter des colonnes pertinentes et construire des requêtes KQL ciblées pour investiguer une alerte de bout en bout.
- **Corrélation multi-index** : je ne reste pas bloqué sur un index ; je pivote de `weblogs` vers les journaux Windows puis vers Sysmon en conservant le même fil conducteur (IP, timestamp) — la compétence centrale du triage SIEM.
- **Détection de ProxyLogon et de web shell** : je reconnais les patterns d'exploitation Exchange (`/ecp/proxyLogon.ecp`, `User-Agent` automatisé) et les interactions avec un web shell (`errorEE.aspx?cmd=`).
- **Lecture des Event IDs Windows critiques** : je connais le rôle de `4624`, `4720`, `4732` et de Sysmon Event ID 1, et je sais les chaîner pour reconstituer une élévation de privilèges et une persistance.
- **Reconstitution de chaîne d'attaque** : je peux produire une timeline complète — exploitation web → logon administrateur → création de compte backdoor → ajout aux groupes → exécution de commandes → préparation d'exfiltration — et l'utiliser pour escalader au L2 avec des preuves.
- **Complémentarité Splunk / Elastic** : après *Alert Triage With Splunk*, cette room me donne la même maîtrise sur **Kibana/KQL**, ce qui me rend polyvalent sur les deux SIEM les plus répandus en SOC.
- **Réflexe preuve avant verdict** : chaque requête produit un artefact vérifiable (`record_id`, `PID`, nom de compte) que je peux citer dans un rapport d'escalade, plutôt qu'une impression subjective.

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié