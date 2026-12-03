# Detecting Web Shells — Web Security Monitoring (TryHackMe)

**Catégorie :** Blue Team / SOC / Web Security Monitoring  
**Date de complétion :** 03/12/2026  
**Lien :** https://tryhackme.com/room/detectingwebshells  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Cette room traite une catégorie d'attaque **persistante et discrète** : les **web shells**, ces scripts malveillants uploadés sur un serveur web pour offrir à l'attaquant un accès distant et un contrôle continu. L'objectif est de comprendre **comment un web shell est planté**, **à quoi il ressemble** dans les logs, le réseau et le système de fichiers, et **quelle combinaison de contrôles** permet de le détecter. Le tout s'appuie sur des exercices pratiques sur la machine lab, avec analyse de répertoires web, de logs d'accès et de captures réseau.

---

## 🧠 Ce que j'ai appris

### Qu'est-ce qu'un web shell ?

Un **web shell** est un script (souvent PHP, ASP/ASPX, JSP) déposé sur un serveur web compromis, qui se comporte comme une **backdoor web** : l'attaquant y accède via HTTP et exécute des commandes système, lit/écrit des fichiers, ou pivote vers le réseau interne — **sans jamais avoir besoin d'un reverse shell** ni d'une connexion persistante détectable.

**Pourquoi c'est un problème majeur :**
- Il **survit aux reboots** (c'est un fichier sur disque).
- Il se **fond dans le trafic HTTP** légitime (POST/GET depuis un navigateur).
- Il **donne un accès interactif** au serveur, souvent avec les privilèges du compte web (`www-data`, `apache`, `IIS_IUSRS`).
- Il est classé dans **MITRE ATT&CK : T1505.003 — Server Software Component: Web Shell**, sous la tactique **Persistence**.

### Comment un web shell est planté

Le vecteur d'entrée le plus courant est une **vulnérabilité de type File Upload** sur l'application web :

1. **Upload de fichier non validé** — l'application accepte un fichier `.php` sans vérifier l'extension, le MIME ou le contenu.
2. **Contournement par extension** — `shell.php.jpg`, `shell.pHp`, `.php5`, `.phtml`, double extension.
3. **Contournement par MIME** — un `Content-Type: image/jpeg` envoyé avec un fichier PHP.
4. **Exploitation d'un CMS vulnérable** (plugin WordPress, Drupal, Joomla) avec un module d'upload compromis.

**Une fois le fichier en place**, l'attaquant y accède via `GET /uploads/shell.php` et peut exécuter n'importe quelle commande via des paramètres (`?cmd=id`, `?cmd=whoami`).

### Anatomie d'un web shell

Les web shells varient du **one-liner** au **panneau de contrôle complet** :

| Type | Exemple | Caractéristique |
|---|---|---|
| **One-liner** | `<?php system($_GET['cmd']); ?>` | Quelques octets, indétectable visuellement |
| **China Chopper** | `<?php @eval($_POST['pass']); ?>` | Forme ultra-courte, très répandue |
| **Web shell "gestionnaire"** | c99, r57, b374k | Interface graphique complète (upload, browse, exec, SQL) |
| **Web shell obfusqué** | base64, gzinflate, chaînes concaténées | Contourne les signatures statiques |

**Signature commune à tous :** la présence d'une fonction d'exécution (`system`, `exec`, `shell_exec`, `passthru`, `eval`, `assert`) combinée à une **entrée utilisateur contrôlable** (`$_GET`, `$_POST`, `$_REQUEST`).

### Détection côté fichiers

Le premier réflexe d'un analyste SOC qui soupçonne un web shell : **inspecter le répertoire web**.

**Où chercher :**
- **Répertoires d'upload** (`/uploads/`, `/tmp/`, `/images/`, `/files/`) — c'est là qu'un fichier est déposé.
- **Racine web** (`/var/www/html/`, `C:\inetpub\wwwroot\`) — un fichier suspect ou ajouté récemment.
- **Répertoires cachés** ou au nom **aléatoire** (ex. `.abc123/`, `/assets/x1z9.php`).

**Indices à rechercher :**
- **Fichier récemment modifié** (`find /var/www -mtime -7`).
- **Extension suspecte** (`.php`, `.phtml`, `.jsp`, `.asp`) dans un répertoire d'images.
- **Taille anormale** (one-liner = quelques centaines d'octets).
- **Contenu** — grep sur `eval`, `base64_decode`, `system`, `$_POST`, `$_GET`.
- **Fichiers en double extension** (`shell.php.jpg`).

**Outils mentionnés :** `find`, `grep`, `ls -la`, et des outils de scan de web shells (**NeoPI**, **YARA** avec règles dédiées, **Loki**).

### Détection côté logs

Les **access logs** web sont la **meilleure source** pour détecter l'utilisation d'un web shell. Signatures typiques :

| Signature | Exemple | Interprétation |
|---|---|---|
| **GET ou POST sur un fichier récent** | `GET /uploads/shell.php?cmd=id` | Exécution de commande |
| **Paramètre suspect dans l'URL** | `?cmd=`, `?exec=`, `?c=`, `?pass=` | Passage de commande / auth |
| **User-Agent inhabituel** | `curl/7.x`, `python-requests`, `Mozilla/5.0` vide | Client automatisé |
| **Fréquence** | Appels réguliers depuis la même IP | Beaconing / keepalive |
| **Code de statut** | `200` sur une page d'upload, puis `200` sur des chemins bizarres | Exécution réussie |
| **Réponse volumineuse** | `GET /uploads/shell.php?cmd=ls` → grande réponse | Fuite de données |

**Astuce :** extraire les User-Agents uniques (`cut`, `sort | uniq -c`) et repérer les **outliers** (curl, wget, python-requests, UA vides) — souvent les clients utilisés pour piloter un web shell.

### Détection côté réseau

En HTTP non chiffré (ou HTTP/2 déchiffré), **Wireshark** permet de voir le **payload réel** échangé avec le web shell :

- **Filtres utiles** : `http.request.uri contains ".php"`, `http.request.uri contains "cmd="`, `http contains "system("`, `http.user_agent contains "curl"`.
- **Follow TCP Stream** pour reconstituer une session complète : commande envoyée (`cmd=ls`) + réponse du serveur.
- **Volume de la réponse** : un web shell qui exécute `cat /etc/passwd` produit une réponse **beaucoup plus grosse** qu'une requête normale.

**Limite :** en HTTPS, seules les **métadonnées** sont visibles (URL, taille, timing) — l'inspection du payload nécessite une interception TLS (proxy, key log).

### Détection côté WAF et contrôles complémentaires

- **WAF** : peut bloquer certains payloads (`system(`, `eval(`, `base64_decode`) s'il inspecte le **body** des requêtes. Mais un web shell **déjà uploadé** peut recevoir des commandes encodées de manière **inoffensive** pour le WAF (`?cmd=ls`) — le WAF ne bloque pas `ls`.
- **EDR / HIDS** : détecte l'exécution d'un processus anormal par le serveur web (`www-data` qui lance `/bin/sh`, `whoami`, `id`) — **signal fort**.
- **FIM (File Integrity Monitoring)** : alerte quand un fichier est **créé ou modifié** dans le répertoire web — c'est ainsi qu'on **détecte le dépôt du web shell** avant même son utilisation.
- **Antivirus** : peut détecter les web shells **connus** (c99, r57, b374k) par signature.

### La chaîne de détection complète

> **1. File upload vulnérable** (application) → **2. Dépôt du web shell** (FIM, scan de répertoire) → **3. Premier accès** (access log, WAF) → **4. Exécution de commandes** (logs, EDR) → **5. Exfiltration / pivot** (réseau, SIEM)

**Le point clé pour un SOC :** la **détection précoce** (étape 2 ou 3) est **bien plus efficace** que la détection tardive. Une fois le web shell actif, l'attaquant a déjà un pied dans la place.

---

## 🛠️ Ce que j'ai manipulé

- **Machine lab** : environnement d'analyse avec un serveur web compromis, répertoire `/var/www/html/` à inspecter.
- **Analyse du répertoire web** : `ls -la`, `find /var/www/html -type f -mtime -7`, `grep -r "eval\|system\|base64_decode"` pour identifier les fichiers suspects.
- **Analyse des access logs** :
  - Extraction des requêtes POST vers des fichiers `.php` récents.
  - Repérage des paramètres `cmd=`, `exec=`, `pass=` dans les URLs.
  - Comptage des User-Agents uniques (`cut -d'"' -f6 | sort | uniq -c`) et identification des outliers (`curl`, UA vides).
- **Analyse Wireshark** :
  - Filtre `http.request.method == "POST" && http.request.uri contains ".php"` pour isoler les appels au web shell.
  - `http.request.uri contains "cmd="` pour extraire les commandes envoyées.
  - **Follow TCP Stream** pour reconstituer une session complète : commande + réponse.
  - Observation d'une réponse **anormalement volumineuse** suite à un `cat /etc/passwd`.
- **Corrélation** : recoupement entre le fichier suspect trouvé sur disque, la requête dans les logs et la session dans Wireshark → **preuve d'utilisation active**.
- **Compréhension des contrôles** : rôle du **FIM** pour la détection du dépôt, du **WAF** pour le blocage de payloads connus, et de l'**EDR** pour la détection d'exécution — et pourquoi **seul, aucun n'est suffisant**.

---

## 📌 Ce que ça m'apporte pour un SOC

- **Réflexe « 3 sources »** : face à un soupçon de web shell, je sais croiser **trois sources** — le **fichier sur disque**, le **log d'accès** et le **trafic réseau** — pour confirmer l'utilisation, pas seulement la présence.
- **Hunting ciblé** : je peux chercher activement un web shell via des commandes simples (`find`, `grep`) et des filtres Wireshark précis (`http.request.uri contains "cmd="`, `Follow TCP Stream`).
- **Compréhension de l'attaque** : je sais expliquer **comment un web shell arrive** (file upload vulnérable), **à quoi il ressemble** (one-liner, panneau, obfusqué) et **pourquoi il est difficile à détecter** (survit, se fond dans HTTP, commandes discrètes).
- **Lecture des signaux faibles** : User-Agent `curl` sur une page publique, `200` sur un fichier d'upload, réponse volumineuse sur un `?cmd=...` — je sais que **ces combinaisons** sont suspectes même si chaque élément pris isolément ne l'est pas.
- **Défense en profondeur appliquée** : je comprends que la **détection du web shell** repose sur le **FIM** (dépôt), le **WAF** (payload), les **logs** (utilisation) et l'**EDR** (exécution) — et que la **détection précoce** (avant l'exécution) est ce qui change tout.
- **Valeur pour un employeur** : cette room démontre que je sais traiter une **menace persistante** avec méthode — chercher, corréler, prouver, et proposer des **contrôles de remédiation** (durcir les uploads, déployer un FIM, tuner le WAF, surveiller les processus du compte web).

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié