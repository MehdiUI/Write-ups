# Alert Triage With Splunk — SIEM Triage for SOC (TryHackMe)

**Catégorie :** Blue Team / SOC / SIEM & Alert Triage  
**Date de complétion :** 11/12/2026  
**Lien :** https://tryhackme.com/room/alerttriagewithsplunk  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Simuler un **shift complet d'analyste L1** avec trois alertes réalistes à trier dans Splunk : un brute force SSH sur un hôte Linux, une tâche planifiée suspecte sur un poste Windows, et un web shell sur un serveur web. L'objectif n'est pas seulement d'écrire des requêtes SPL, mais d'appliquer une **méthodologie de triage** : contextualiser l'actif et l'utilisateur avant d'entrer dans le SIEM, investiguer, confirmer ou infirmer l'activité malveillante, puis **escalader au L2** avec des preuves et des questions ouvertes. Les trois scénarios sont des **True Positives**[reference:0][reference:1].

---

## 🧠 Ce que j'ai appris

### La méthodologie avant la requête

La room insiste sur un réflexe souvent négligé en L1 : **ne pas sauter directement dans Splunk**. Avant d'écrire la première requête, il faut :

1. **Lire les détails de l'alerte** : nom, timestamp, hôte cible, utilisateur ou IP source.
2. **Contextualiser l'actif** : les conventions de nommage aident (`WIN-` = workstation, `SRV-`, `WEB-`, `MYSQL-` = serveur). Sans inventaire d'actifs, le nom seul oriente déjà l'investigation[reference:2].
3. **Contextualiser l'utilisateur** : un ingénieur système qui crée une tâche planifiée est plausible ; un utilisateur RH, beaucoup moins[reference:3].
4. **Vérifier la temporalité** : l'activité se produit-elle pendant les heures ouvrées ou à 3 h du matin ?

Cette étape permet d'arriver dans Splunk avec des **hypothèses** plutôt qu'en aveugle.

### Scénario 1 — Brute force SSH (Linux)

**Alerte** : `Brute Force Activity Detection`, hôte `tryhackme-2404`, IP source `10.10.242.248` (interne), 17/09/2025 09:00:21[reference:4].

**Investigation** :
- L'IP est **locale** (`10.x.x.x`), ce qui suggère un attaquant **déjà à l'intérieur du réseau** (VPN compromis, rebond, etc.)[reference:5].
- Une première requête sur `linux_secure` avec `Accepted password`, `Failed password` et `Invalid user` montre de nombreuses tentatives pour des **utilisateurs inexistants** (`emma.johnson`, `sarah.williams`) : signature d'une **énumération de comptes** avant l'attaque ciblée[reference:6].
- Une agrégation par utilisateur révèle que `john.smith` concentre **500 tentatives échouées** (certains writeups mentionnent 503, d'autres 500 ; la valeur retenue dans les questions est **500**)[reference:7].
- Une requête `action=Accepted` confirme un **succès** pour `john.smith` : le brute force a abouti[reference:8].
- L'attaque a duré **9 minutes** (du premier échec au succès).
- Après l'accès, l'attaquant a **escaladé à `root`** (via `sudo` ou `su`) et créé un compte de persistance **`system-utm`**[reference:9].

**Verdict** : True Positive. Escalade immédiate au L2/IR pour containment (isolation de l'hôte, désactivation du compte, révocation des sessions)[reference:10].

**Questions ouvertes pour le L2** : pourquoi l'IP est-elle interne ? Depuis combien de temps l'attaquant est-il dans le réseau ? Comment a-t-il obtenu la liste des utilisateurs[reference:11] ?

### Scénario 2 — Persistance via tâche planifiée (Windows)

**Alerte** : `Potential Task Scheduler Persistence Identified`, hôte `WIN-H015`, utilisateur `oliver.thompson`, tâche `AssessmentTaskOne`, 30/08/2025 10:06:07[reference:12].

**Contexte** : `WIN-H015` est un **poste de travail** (préfixe `WIN-`), pas un serveur. `oliver.thompson` est **System Engineer** — un rôle qui peut légitimement créer des tâches planifiées, mais le nom de la tâche et le contexte global rendent l'activité suspecte[reference:13].

**Investigation** :
- Requête sur `EventCode=4698` (création de tâche planifiée) avec `AssessmentTaskOne` : un **seul événement** correspond[reference:14].
- La tâche s'exécute **quotidiennement** sur un poste utilisateur — inhabituel pour une tâche d'administration[reference:15].
- Elle utilise **`certutil`** pour télécharger `rv.exe` depuis un domaine typosquatté (`tryhotme`), le renomme `DataCollector.exe` dans `Temp`, puis le lance via **PowerShell** `Start-Process`[reference:16][reference:17].
- Le processus créateur a le **PID 5816**, avec **`cmd.exe`** comme parent — signature d'une exécution manuelle ou scriptée plutôt que d'un déploiement via GPO[reference:18].
- L'attaquant a énuméré le groupe local **`Administrators`** (phase Discovery) et se serait connecté depuis la station **`Dev-QA-Server`** (mouvement latéral).

**Verdict** : True Positive. Escalade au L2 pour analyser le payload, identifier le vecteur d'accès initial et contenir le poste[reference:19].

**Questions ouvertes** : comment la tâche a-t-elle été créée (manuellement ou via script) ? Comment le compte utilisateur a-t-il été compromis ? Quel était le vecteur d'accès initial[reference:20] ?

### Scénario 3 — Web shell (serveur web)

**Alerte** : `Potential Web Shell Upload Detected`, site `http://web.trywinme.thm`, IP source `171.251.232.40` (Vietnam, flaggée **plus de 3000 fois** sur AbuseIPDB), 14/09/2025 09:31:51[reference:21].

**Investigation** :
- Les logs web (`index=web-alert`) montrent une vague de requêtes avec **`User-Agent: Hydra`** sur `/wp-login.php` : brute force automatisé sur WordPress[reference:22].
- Après filtrage de Hydra, on repère une requête `POST` vers `admin-ajax.php` avec un `referer` pointant vers `theme-editor.php?file=b374k.php`. L'attaquant a utilisé l'**éditeur de thème** de WordPress pour uploader un fichier PHP malveillant[reference:23].
- `b374k.php` est un **web shell PHP connu**[reference:24].
- Les requêtes suivantes vers `b374k.php` (même IP, `User-Agent` différent de Hydra) confirment l'**utilisation active** du shell[reference:25].
- **4 requêtes** ont été faites via le web shell.
- L'attaquant a ensuite interagi avec un **User-Agent navigateur** (`Mozilla/5.0 ... Chrome/138.0.0.0`) pour se fondre dans le trafic légitime.

**Verdict** : True Positive. Escalade au L2/IR pour isolation du serveur, analyse des commandes exécutées via le shell et recherche d'autres backdoors[reference:26].

**Questions ouvertes** : le brute force a-t-il permis d'obtenir des identifiants valides ? Quel mécanisme d'upload a été utilisé ? Quelles commandes l'attaquant a-t-il exécutées via le shell[reference:27] ?

---

## 🛠️ Ce que j'ai manipulé

- **Splunk Web** : interface de recherche, index `linux-alert`, `win-alert` et `web-alert`, plage temporelle **All Time**.
- **SPL (Search Processing Language)** : filtrage, agrégation (`stats count by`), extraction de champs (`rex`), tri chronologique (`sort + _time`), tableaux (`table`).
- **Analyse de logs Linux** : `linux_secure` (`Accepted password`, `Failed password`, `Invalid user`), extraction des champs `username`, `src_ip`, `log_hostname`.
- **Analyse de logs Windows** : `EventCode=4698` (création de tâche planifiée), lecture du champ `Message` pour extraire `Triggers`, `Exec`, `Principals`. Champs `ProcessId`, `ParentProcessName`, `user_name`, `host`[reference:28].
- **Analyse de logs web** : `index=web-alert`, filtrage par IP, `User-Agent`, `uri_path`, `method`, `status`, `referer`. Distinction entre le trafic Hydra et les interactions avec le web shell.
- **Threat Intelligence** : vérification de l'IP `171.251.232.40` sur **AbuseIPDB** (>3000 signalements)[reference:29].
- **Extraction d'IOC** : IP source, nom de tâche, domaine typosquatté (`tryhotme`), nom du payload (`DataCollector.exe`), nom du web shell (`b374k.php`), compte de persistance (`system-utm`), station source (`Dev-QA-Server`).

---

## 📌 Ce que ça m'apporte pour un SOC

- **Triage de bout en bout sur trois environnements** : je sais appliquer la même méthodologie (contexte → requête → corrélation → verdict → escalade) à un hôte Linux, un poste Windows et un serveur web, avec les bons champs et les bons Event IDs pour chaque source.
- **Construction de requêtes SPL orientées investigation** : je ne me contente pas de chercher un mot-clé ; j'agrège par utilisateur pour repérer une concentration anormale, j'extrais des champs avec `rex` pour normaliser des logs non structurés, et je trie chronologiquement pour reconstruire une timeline.
- **Détection de persistance Windows** : je connais `EventCode=4698` et je sais lire le champ `Message` d'une tâche planifiée pour identifier un abus de `certutil` + PowerShell, un domaine typosquatté et un payload renommé[reference:30].
- **Détection de brute force et de web shell** : je distingue une énumération de comptes (`Invalid user`) d'un brute force ciblé, et je repère un upload de web shell via l'éditeur de thème WordPress (`b374k.php`) en corrélant `referer`, `uri_path` et `User-Agent`[reference:31].
- **Réflexe contexte avant requête** : je vérifie d'abord le type d'actif et le rôle de l'utilisateur, ce qui me permet d'arriver dans le SIEM avec des hypothèses et de réduire le temps de triage[reference:32].
- **Escalade documentée** : pour chaque scénario, je produis une conclusion claire (True Positive), les preuves qui la soutiennent, et les **questions ouvertes** à transmettre au L2 — un livrable directement réutilisable en SOC[reference:33].
- **Conscience des angles morts** : la room montre que le L1 ne peut pas tout résoudre (upload du web shell non tracé, IP interne inexpliquée). Savoir **ce qu'on ne sait pas** et le transmettre est aussi important que ce qu'on a trouvé[reference:34].

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié