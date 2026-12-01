# Web Security Essentials — Web Security Monitoring (TryHackMe)

**Catégorie :** Blue Team / SOC / Web Security Monitoring  
**Date de complétion :** 01/12/2026  
**Lien :** https://tryhackme.com/room/websecurityessentials  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Cette room pose les **fondations de la sécurité web côté défense** : comprendre pourquoi les applications web sont devenues la cible privilégiée des attaquants, identifier les **trois couches** qui composent tout service web (application, serveur web, machine hôte), et savoir **quel contrôle de sécurité appartient à quelle couche**. Le tout se conclut par un exercice pratique, **Secure-A-Site**, où l'on durcit un site fictif à travers **neuf décisions** réparties sur les trois couches.

L'enjeu pour un analyste SOC : savoir **où chercher** quand une alerte web tombe, et **quel contrôle a (ou aurait dû) produire quelle preuve**.

---

## 🧠 Ce que j'ai appris

### Le basculement desktop → web et ses conséquences sécurité

La room retrace l'évolution : applications desktop dans les années 1990 → applications web dynamiques dans les années 2000 → SaaS et cloud dans les années 2010 → aujourd'hui, presque tout passe par un navigateur[reference:1].

**Conséquence défensive** : les applications web sont **toujours disponibles et exposées**, souvent connectées à des systèmes back-end (bases de données, infrastructure interne). Une application web vulnérable est fréquemment **le premier étage d'une attaque plus large**[reference:2].

**Exemples réels cités dans la room :**
- **Equifax (2017)** : ~150 millions d'Américains compromis via une vulnérabilité Apache (CVE-2017-5638)[reference:3].
- **Capital One (2019)** : plus de 100 millions de clients exposés à cause d'un **WAF mal configuré**, permettant un accès interne au cloud et aux bases[reference:4].

**Point clé :** la responsabilité de la sécurité des données utilisateurs incombe au **propriétaire de l'application web** (*Web App Owner*), pas à un produit de sécurité[reference:5].

### Les trois couches d'un service web

Tout service web repose sur **trois composants distincts**[reference:6] :

| Couche | Rôle | Exemples |
|---|---|---|
| **Application** | Code, images, styles, icônes — dicte le comportement et l'apparence | Code métier, frameworks, dépendances |
| **Web Server** | Héberge l'application, écoute les requêtes et renvoie les réponses | **Apache** (WordPress), **Nginx** (Netflix, GitHub), **IIS** (Microsoft)[reference:7] |
| **Host Machine** | Système d'exploitation sous-jacent (Linux/Windows) qui exécute le serveur et l'application | OS, services, comptes, ports |

**Ce qu'un attaquant peut cibler :** une faille dans le code de l'application, une **mauvaise configuration du serveur web**, ou une **vulnérabilité de l'OS hôte**. La détection doit donc se faire **à chaque couche**.

### Les protections par couche (matrice défensive)

La room formalise une correspondance **contrôle ↔ couche** qu'un analyste SOC doit avoir en tête[reference:9] :

**Protéger l'Application :**
- **Secure Coding** — éviter les fonctions dangereuses, gérer les erreurs proprement, ne pas exposer d'informations sensibles.
- **Input Validation & Sanitization** — valider et nettoyer les entrées utilisateur pour prévenir les injections.
- **Access Control** — restreindre l'accès selon les rôles.

**Protéger le Web Server :**
- **Logging** — conserver un enregistrement détaillé de toutes les requêtes (access logs).
- **WAF (Web Application Firewall)** — filtrer et bloquer le trafic nuisible selon des règles définies[reference:10].
- **CDN (Content Delivery Network)** — réduire l'exposition directe du serveur et intégrer un WAF[reference:11].

**Protéger la Host Machine :**
- **Least Privilege** — faire tourner les services avec des comptes à faibles privilèges.
- **System Hardening** — désactiver les services inutiles et fermer les ports non utilisés.
- **Antivirus** — protection endpoint contre les malwares connus (y compris les **web shells** uploadés)[reference:12].

**Transversal aux trois couches :**
- **Strong Authentication** — protéger l'accès au code, aux panneaux d'admin et à la machine hôte.
- **Patch Management** — maintenir à jour les dépendances applicatives, le serveur web et l'OS[reference:13].

### La valeur des access logs pour un analyste SOC

Les logs d'accès web sont une **mine d'or pour l'investigation** : ils contiennent l'**IP client**, l'**horodatage**, la **méthode HTTP**, le **chemin de la ressource**, le **code de statut** et le **User-Agent**[reference:14].

**Lecture d'une séquence bénigne** dans l'exemple de la room :
1. `GET /index.html` → visite de la page d'accueil.
2. `GET /login.html` → accès à la page de connexion.
3. `POST /login` → soumission du formulaire (identifiants).
4. `GET /account` → page compte après authentification.

**Ce qu'un analyste doit repérer dans un log réel :**
- Requêtes `POST` répétées avec des codes **401/403** → brute-force sur le login.
- Chemins suspects (`/../../etc/passwd`, `/admin`, `/.env`) → tentative de traversal ou de fuite de configuration.
- `User-Agent` anormal (sqlmap, Nmap NSE, chaîne vide) → outillage offensif.
- Volume anormal de `GET` sur une même ressource en peu de temps → scraping ou énumération.

### Le scénario pratique : Secure-A-Site

L'exercice final demande de **sécuriser un site fictif** en neuf décisions réparties sur les trois couches, dans un simulateur navigateur (sans terminal ni AttackBox).

**Structure des décisions :**

| Couche | Décision | Risque adressé | Contrôle attendu |
|---|---|---|---|
| **Application** (3/3) | 1 | Code non sécurisé / entrées non validées | Secure coding / input validation |
| | 2 | Contrôle d'accès insuffisant | Access control |
| | 3 | Gestion d'erreurs exposant des données | Secure error handling |
| **Web Server** (3/3) | 1 | Exposition directe / DDoS | **CDN** (masquage d'IP, absorption) |
| | 2 | Trafic malveillant atteignant l'app | **WAF** (inspection + blocage avant le service) |
| | 3 | Investigation impossible après incident | **Logging** (conservation des requêtes) |
| **Host Machine** (3/3) | 1 | Ports et services inutiles exposés | **System hardening** (réduction de la surface) |
| | 2 | Service tournant en admin | **Least privilege** |
| | 3 | Malware sur l'endpoint | **Antivirus / EDR** |

**Résultat :** trois flags (un par couche) à soumettre, et une progression qui atteint **100 %** une fois les neuf décisions correctes.

---

## 🛠️ Ce que j'ai manipulé

- **Analyse de l'évolution desktop → web** : identification du **propriétaire d'application** comme responsable ultime de la sécurité des données utilisateur[reference:22].
- **Cartographie des trois couches** : distinction **Application / Web Server / Host Machine**, avec les exemples Apache (WordPress), Nginx et IIS[reference:23].
- **Matrice des protections** : association de chaque contrôle (secure coding, WAF, CDN, logging, least privilege, hardening, antivirus) à sa **couche cible** et au **risque qu'il traite**.
- **Lecture d'access logs** : suivi d'une séquence `GET → POST` sur un scénario de connexion, avec identification des champs exploitables en investigation (IP, timestamp, méthode, chemin, statut, User-Agent)[reference:24].
- **Simulateur Secure-A-Site** :
  - **Couche Application** : sélection des contrôles de secure coding, validation d'entrées et contrôle d'accès.
  - **Couche Web Server** : choix du **CDN** pour réduire l'exposition, du **WAF** pour bloquer avant le service, et du **logging** pour préserver les preuves.
  - **Couche Host Machine** : **hardening** (ports/services), **least privilege** (compte de service restreint), **antivirus** (détection de malware).
- **Soumission des trois flags** (Application, Web Server, Host Machine) et validation de la complétion de la room.

---

## 📌 Ce que ça m'apporte pour un SOC

- **Réflexe « couche → contrôle → preuve »** : face à une alerte web, je sais immédiatement **où regarder** (WAF ? access log ? antivirus endpoint ?) et **quel contrôle aurait dû produire la preuve** — un cadre mental qui évite de tâtonner.
- **Lecture d'access logs orientée investigation** : je peux extraire d'un log web les champs utiles (IP, méthode, chemin, statut, User-Agent) et repérer les signatures classiques (brute-force, traversal, outillage offensif).
- **Compréhension du rôle du WAF et du CDN** : je distingue ce que le **CDN** apporte (masquage d'IP, absorption DDoS, WAF intégré) de ce que le **WAF** fait réellement (inspection et blocage des requêtes malveillantes) — et je sais que **mal configuré, un WAF peut être une passoire** (cf. Capital One).
- **Défense en profondeur appliquée au web** : je peux expliquer pourquoi **aucun contrôle unique** ne suffit — un WAF peut laisser passer une requête, un antivirus peut rater un web shell obfusqué, et c'est la **combinaison des trois couches** qui protège.
- **Valeur pour un employeur** : cette room démontre que je ne vois pas le web comme une boîte noire — je sais **cartographier une infrastructure web**, **associer les contrôles aux risques**, et **lire les logs** qui en découlent. C'est exactement le socle attendu pour un analyste SOC qui traitera des alertes WAF, des scans web ou des incidents d'exfiltration via HTTP.

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié