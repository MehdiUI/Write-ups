# Detecting Web Attacks — Web Security Monitoring (TryHackMe)

**Catégorie :** Blue Team / SOC / Web Security Monitoring  
**Date de complétion :** 01/12/2026  
**Lien :** https://tryhackme.com/room/detectingwebattacksv3  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Cette room passe de la théorie à la **détection concrète** : reconnaître les signatures d'attaques web dans les **logs d'accès** et dans le **trafic réseau**, comprendre les **limites du SOC** face aux attaques côté client, et évaluer le rôle (et les limites) d'un **Web Application Firewall**. Le tout est ancré dans un scénario pratique avec une machine lab dédiée, des fichiers de logs et des captures réseau à analyser.

---

## 🧠 Ce que j'ai appris

### Attaques côté client : ce que le SOC ne voit pas

La room commence par un **constat humbling** : les attaques côté client exploitent les **failles du navigateur ou le comportement de l'utilisateur**, pas le serveur. Elles se déroulent **sur la machine de l'utilisateur**, et le SOC — qui regarde les logs serveur et le trafic réseau — a **peu ou pas de visibilité** sur ce qui se passe dans le navigateur.

**Attaques côté client principales :**

| Attaque | Mécanisme | Où ça se passe |
|---|---|---|
| **XSS (Cross-Site Scripting)** | Script malveillant injecté dans un site de confiance, exécuté dans le navigateur de la victime | Navigateur |
| **CSRF (Cross-Site Request Forgery)** | Le navigateur est trompé pour envoyer une requête authentifiée à l'insu de l'utilisateur | Navigateur |
| **Clickjacking** | Éléments invisibles superposés à du contenu légitime → l'utilisateur clique sur autre chose que ce qu'il croit | Navigateur |

**Exemple XSS concret donné dans la room :** un commentaire `Hello <script>alert('You have been hacked');</script>` publié dans un champ non filtré — le script s'exécute chez chaque visiteur. En conditions réelles, l'attaquant vole les **cookies de session** au lieu d'afficher une pop-up.

**Conséquence pour le SOC :** la détection de ces attaques nécessite des **contrôles côté navigateur** (CSP, extensions de sécurité) ou de l'**endpoint monitoring** — pas seulement des logs serveur.

**Réponses aux questions de la room :**
- Classe d'attaques exploitant le comportement ou l'appareil de l'utilisateur : **client-side attacks**
- Attaque côté client la plus courante : **XSS**

### Attaques côté serveur : ce que le SOC peut voir

Contrairement aux attaques côté client, les attaques côté serveur **génèrent du trafic visible** dans les logs et sur le réseau. C'est le terrain de jeu principal du SOC.

**Attaques couvertes :**
- **SQL Injection** — manipulation des requêtes SQL via des entrées non validées (payloads dans les URL, les formulaires, les cookies).
- **Command Injection** — exécution de commandes OS via des entrées non filtrées.
- **File Upload** — upload de fichiers malveillants (web shells).
- **Path Traversal / LFI** — accès à des fichiers hors du répertoire prévu (`../../etc/passwd`).
- **SSRF** — forcer le serveur à faire des requêtes vers des ressources internes.

**Point clé :** ces attaques laissent des **traces dans les access logs** (requêtes avec payloads suspects, codes de statut anormaux) et dans le **trafic réseau** (payloads en clair en HTTP).

### Détection basée sur les logs

Les **access logs** web contiennent : IP client, timestamp, méthode HTTP, chemin, code de statut, taille, User-Agent. Un analyste SOC les exploite en cherchant des **patterns** :

| Signature | Ce qu'on cherche dans le log | Attaque probable |
|---|---|---|
| **Codes 4xx répétés** | Nombreux `400`, `403`, `404` depuis une même IP | Énumération, scan, brute-force |
| **Codes 5xx** | `500` sur des requêtes avec payloads | SQLi ou command injection qui casse l'app |
| **Méthodes anormales** | `PUT`, `DELETE` sur des endpoints qui n'en attendent pas | Test d'upload / manipulation |
| **Chemins suspects** | `../`, `%2e%2e`, `.env`, `wp-admin`, `phpmyadmin` | Traversal, scan d'admin, fuite de config |
| **Payloads dans l'URL** | `' OR 1=1--`, `<script>`, `;cat /etc/passwd` | SQLi, XSS, command injection |
| **User-Agents** | sqlmap, Nmap NSE, curl, UA vides ou tronqués | Outillage offensif |
| **Volume** | Pics de requêtes sur une même ressource | Scraping, brute-force, DoS applicatif |

**Bonne pratique :** décoder les payloads URL-encodés avec **CyberChef** (URL decode) ou un defang pour les rendre lisibles dans un rapport.

### Détection basée sur le réseau

Pour les attaques qui passent en **HTTP non chiffré** (ou en HTTP/2 déchiffré via key log), **Wireshark** permet de voir le payload réel :
- **Suivi de flux TCP / HTTP** (`Follow → TCP Stream` ou `Follow → HTTP Stream`) pour reconstituer une requête complète.
- **Filtres clés** : `http.request.method == "POST"`, `http.request.uri contains "union"`, `http.user_agent contains "sqlmap"`, `http contains "<script>"`.
- **Extraction de payloads** dans les formulaires (`HTML Form URL Encoded`) ou les bodies JSON.
- **Repérage de scans** : rafales de `GET` sur des chemins inexistants (codes `404`), patterns séquentiels (`/admin`, `/backup`, `/.git`).

**Limite importante :** avec le **HTTPS**, le SOC ne voit que les métadonnées (SNI, IP, taille, timing) — sauf en cas d'interception TLS (proxy, key log).

### WAF : ce qu'il fait, ce qu'il ne fait pas

Le **Web Application Firewall** inspecte le trafic HTTP/HTTPS et bloque les requêtes correspondant à des **règles de signature** (OWASP CRS par exemple). Il se déploie en **reverse proxy** devant le serveur web.

**Ce qu'il apporte :**
- Blocage des payloads connus (SQLi, XSS, traversal, command injection).
- Journalisation des requêtes bloquées → **source précieuse pour le SOC**.
- Modes **détection** (log-only) et **blocage** (deny).

**Ses limites :**
- **Contournable** par obfuscation (encodage, fragmentation, casse).
- **Génère des faux positifs** si les règles sont trop agressives.
- **Mal configuré, il est une passoire** (cf. Capital One 2019).
- Ne protège pas contre les attaques **côté client** (XSS stocké, CSRF).

**Conséquence :** le WAF est **un contrôle parmi d'autres**, pas une solution unique. Le SOC doit **corréler** les alertes WAF avec les logs serveur et le trafic réseau.

---

## 🛠️ Ce que j'ai manipulé

- **Scénario client-side** : lecture et compréhension de l'exemple XSS (`Hello <script>alert('You have been hacked');</script>`), identification des trois attaques côté client et de la **limite de visibilité du SOC**.
- **Machine lab** (`10.129.129.26`) : environnement d'analyse pour les parties logs et réseau.
- **Analyse de logs d'accès** : identification de requêtes suspectes via les **codes de statut** (4xx/5xx), les **méthodes HTTP** anormales, les **chemins** (traversal, admin, config) et les **User-Agents** d'outils offensifs.
- **Décodage de payloads** : utilisation de **CyberChef** (URL decode) pour rendre lisibles les payloads URL-encodés et les documenter dans les réponses.
- **Analyse réseau avec Wireshark** : filtres `http.request.method`, `http.user_agent`, `http contains` pour isoler les requêtes malveillantes ; **Follow TCP/HTTP Stream** pour reconstituer les payloads complets (POST bodies, formulaires).
- **Évaluation du WAF** : compréhension des modes (détection vs blocage), des règles de signature, et des **contournements possibles** (obfuscation, encodage) — avec la conclusion que le WAF **complète** mais ne **remplace** pas les autres contrôles.

---

## 📌 Ce que ça m'apporte pour un SOC

- **Réflexe « côté client vs côté serveur »** : je sais distinguer les attaques que je **peux détecter** (côté serveur : logs, réseau) de celles que je **ne verrai pas** sans contrôles navigateur (XSS, CSRF, clickjacking) — et donc orienter mes efforts de détection en conséquence.
- **Lecture d'access logs orientée chasse** : je peux repérer les signatures classiques (codes 4xx/5xx anormaux, chemins de traversal, User-Agents d'outils, payloads dans les URL) et les documenter avec les champs exacts du log.
- **Analyse réseau ciblée web** : je maîtrise les filtres Wireshark essentiels (`http.request.method`, `http.request.uri`, `http.user_agent`, `http contains`) et le **Follow Stream** pour reconstituer une requête POST complète.
- **Décodage de payloads** : j'utilise CyberChef pour décoder les payloads URL-encodés et les rendre lisibles dans un rapport d'investigation.
- **Compréhension critique du WAF** : je sais que le WAF est **contournable** et **générateur de faux positifs**, et qu'il doit être **corrélé** aux autres sources — une nuance importante pour un analyste qui traite des alertes WAF au quotidien.
- **Valeur pour un employeur** : cette room démontre que je sais **analyser une attaque web de bout en bout** — du payload dans le log à la requête dans Wireshark — et que je comprends les **limites de la détection** côté SOC. C'est exactement ce qu'on attend d'un analyste N1/N2 qui traitera des alertes WAF, des scans web et des tentatives d'exploitation.

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié