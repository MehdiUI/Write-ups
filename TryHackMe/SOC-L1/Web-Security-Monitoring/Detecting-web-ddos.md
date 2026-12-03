# Detecting Web DDoS — Web Security Monitoring (TryHackMe)

**Catégorie :** Blue Team / SOC / Web Security Monitoring  
**Date de complétion :** 03/12/2026  
**Lien :** https://tryhackme.com/room/detectingwebddos  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Cette room traite une menace qui vise **la disponibilité** plutôt que la confidentialité ou l'intégrité : les **attaques par déni de service distribué (DDoS)** ciblant les applications web. L'objectif est de comprendre les **différentes couches** d'une attaque DDoS (réseau, transport, application), de **reconnaître les signatures** dans les logs et le trafic, et de savoir **comment un SOC** peut distinguer une attaque d'un pic de trafic légitime — puis **quels contrôles** atténuent réellement ce type d'attaque.

---

## 🧠 Ce que j'ai appris

### Les trois couches d'une attaque DDoS

Une attaque DDoS web ne se joue pas à un seul niveau. La room structure les attaques selon **le modèle OSI**, et chaque couche génère une **signature différente** exploitable pour la détection :

| Couche | Type d'attaque | Mécanisme | Signature de détection |
|---|---|---|---|
| **L3/L4 — Volumétrique** | UDP flood, ICMP flood, SYN flood | Saturer la bande passante ou les tables de connexion | Volume de paquets anormal, SYN sans ACK, ratio paquets/octets déséquilibré |
| **L7 — Protocol** | SYN flood, fragmentation | Épuiser les ressources du serveur (connexions semi-ouvertes) | Connexions incomplètes, timeouts massifs |
| **L7 — Applicatif** | HTTP flood, Slowloris, RUDY, XML-RPC | Épuiser les ressources applicatives avec des requêtes **légitimes en apparence** | Pics de requêtes sur une même URL, connexions maintenues longtemps, User-Agents uniformes |

**Point clé pour le SOC :** les attaques **L3/L4** sont visibles côté **réseau** (Wireshark, netflow), tandis que les attaques **L7 applicatives** se cachent dans les **logs web** et ressemblent à du trafic normal — elles sont donc **beaucoup plus difficiles à détecter** et **beaucoup plus efficaces** contre une application.

### Attaques applicatives L7 : le vrai défi

La room met l'accent sur les attaques **L7**, car c'est là que le SOC a le plus de valeur — et le plus de difficulté. Contrairement à un flood volumétrique qui se voit comme le nez au milieu du visage, un **HTTP flood** ressemble à un pic de trafic légitime.

**Signatures d'un HTTP flood dans les access logs :**

| Indicateur | Ce qu'on observe |
|---|---|
| **Volume** | Explosion soudaine du nombre de requêtes (par seconde/minute) |
| **Concentration** | Toutes les requêtes ciblent la **même URL** (ex. `/login`, `/api/search`) |
| **Répartition des IPs** | Si les IPs sont **très dispersées** → botnet ; si **une seule IP** → script simple |
| **User-Agents** | UA **uniformes** ou **vides** (script automatisé) |
| **Absence de référent** | Pas de `Referer` (les scripts n'en envoient pas) |
| **Codes de statut** | `200`, `429`, `503`, `502` — selon que le serveur absorbe ou s'effondre |
| **Absence de ressources secondaires** | Un navigateur charge HTML + CSS + JS + images ; un bot ne charge que la page cible |

**Slowloris / RUDY** — variantes plus discrètes :
- **Slowloris** : ouvre **beaucoup de connexions** et les maintient **semi-ouvertes** en envoyant les en-têtes HTTP **très lentement**.
- **RUDY** (R U Dead Yet) : envoie un `POST` avec un `Content-Length` énorme mais **un corps très lent** — le serveur attend indéfiniment.
- **Signature** : connexions TCP ouvertes très longtemps dans Wireshark, nombre anormal de sessions non terminées, `Time` élevé dans les logs.

**DDoS réfléchi / amplifié** — attaque indirecte :
- L'attaquant envoie des requêtes forgées (source spoofée) à des **serveurs tiers ouverts** (DNS, NTP, memcached, SSDP) qui **amplifient** la réponse vers la **victime**.
- **Signature** : volume entrant énorme depuis des serveurs légitimes, amplification facteur ×10 à ×50 000 (memcached).

### Détection côté logs

Les **access logs** et les **logs d'erreurs** sont la première source du SOC pour détecter un DDoS applicatif :

**Requêtes d'analyse à mener :**
- **Comptage par seconde/minute** : `awk '{print $4}' access.log | cut -d: -f1-2 | sort | uniq -c` → détecte un pic anormal.
- **Top URLs ciblées** : `awk '{print $7}' access.log | sort | uniq -c | sort -rn | head` → concentration sur une seule ressource.
- **Top IPs** : `awk '{print $1}' access.log | sort | uniq -c | sort -rn | head` → une IP ou un petit groupe d'IPs.
- **Répartition des User-Agents** : `awk -F'"' '{print $6}' access.log | sort | uniq -c | sort -rn` → uniformité suspecte.
- **Codes de statut** : `awk '{print $9}' access.log | sort | uniq -c` → explosion des `429`, `503`, `502`.

**Corrélation temporelle** — le DDoS est **soudain** : tracer le volume par minute permet de voir l'attaque **démarrer** et **se terminer** (ou durer).

### Détection côté réseau

**Wireshark** permet de détecter les couches basses et les signatures protocolaires :

| Attaque | Filtre Wireshark | Indice |
|---|---|---|
| **SYN flood** | `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Beaucoup de SYN sans ACK correspondant |
| **UDP flood** | `udp` | Volume anormal de paquets UDP |
| **ICMP flood** | `icmp` | Rafale de `echo request` |
| **Slowloris** | `tcp.analysis.ack_rtt > 10` ou `tcp.time_delta > 30` | Connexions longues, RTT élevé |
| **HTTP flood** | `http.request` + `Statistics → Conversations` | Volume par conversation |
| **Reflection DNS** | `dns.flags.response == 0 && dns.qry.name contains "victim.com"` | Requêtes entrantes anormales |

**Astuce `Statistics → Endpoints / Conversations`** : repérer les IPs qui génèrent **le plus de paquets** ou **le plus de bytes** dans un intervalle court — souvent la source de l'attaque (ou les victimes si l'attaque est réfléchie).

### Distinguer DDoS et pic de trafic légitime

C'est **la** question à laquelle un analyste SOC doit répondre avant d'escalader. La room insiste sur les critères de différenciation :

| Critère | DDoS | Pic légitime |
|---|---|---|
| **Déclencheur** | Aucun événement connu | Campagne marketing, lancement, actualité |
| **Distribution** | Bots concentrés sur 1–2 URLs | Navigation diverse (HTML, CSS, JS, API) |
| **User-Agents** | Uniformes, vides, ou UA rares | Divers, cohérents avec le parc |
| **Comportement** | Pas de session, pas de Referer, pas de ressource secondaire | Sessions cohérentes, pagination, ajouts au panier |
| **Répartition géographique** | Payload-botnet (Asie, Amérique du Sud, VPN) | Cohérente avec la base utilisateurs |
| **Codes de statut** | `429`, `503`, `502` massifs | `200` majoritaire, `4xx` normaux |
| **Durée** | Soudaine, souvent courte (minutes à heures) | Progressive, corrélée aux heures de pointe |

**Réflexe SOC :** avant de crier au DDoS, **vérifier le contexte** (actualité, campagne, incident connu) et **regarder la diversité** du trafic — un bot ne fait pas de `GET /favicon.ico`.

### Atténuation : ce que le SOC peut recommander

Le SOC ne bloque pas un DDoS seul (c'est le rôle de l'infrastructure), mais il **oriente** les remédiations et **mesure** leur effet :

- **CDN / Anti-DDoS managé** (Cloudflare, Akamai, AWS Shield) — absorption volumétrique et filtrage L7.
- **Rate limiting** — limiter le nombre de requêtes par IP par fenêtre de temps (`ngx_http_limit_req` sur Nginx, `mod_ratelimit` sur Apache).
- **WAF** — règles anti-bot (challenge JS, CAPTCHA), blocage des UA connus.
- **Autoscaling** — encaisser le pic quand c'est économiquement viable.
- **Blackhole / null-route** — en dernier recours côté FAI, pour absorber le volume.
- **Geo-blocking** — si la base utilisateurs est géographiquement concentrée.

**Ce que le SOC apporte :** détecter, qualifier, fournir les **IOC** (plages IP, UA, URLs ciblées) et **mesurer l'efficacité** des contre-mesures.

---

## 🛠️ Ce que j'ai manipulé

- **Machine lab** : environnement d'analyse avec access logs, logs d'erreurs et captures réseau d'une attaque simulée.
- **Analyse de logs** :
  - Comptage par minute (`awk`, `cut`, `sort`, `uniq -c`) → identification du **pic soudain**.
  - Top URLs ciblées → concentration sur une seule ressource.
  - Top IPs sources → distinction botnet dispersé vs IP unique.
  - Distribution des User-Agents → détection des UA uniformes ou vides.
  - Répartition des codes de statut → explosion des `429`/`503` pendant l'attaque.
- **Analyse Wireshark** :
  - `Statistics → Conversations` pour repérer les conversations les plus volumineuses.
  - Filtres `tcp.flags.syn == 1 && tcp.flags.ack == 0` (SYN flood) et `http.request` (HTTP flood).
  - Observation de connexions TCP maintenues longtemps (Slowloris).
  - Comparaison de captures **avant / pendant / après** l'attaque pour mesurer l'impact.
- **Qualification de l'incident** : confrontation aux critères DDoS vs pic légitime (distribution, UA, comportement, géographie, durée).
- **Recommandations** : rate limiting, WAF anti-bot, CDN, autoscaling — et identification des IOC à fournir au fournisseur anti-DDoS.

---

## 📌 Ce que ça m'apporte pour un SOC

- **Réflexe « quelle couche ? »** : face à une alerte de disponibilité, je sais **qualifier la couche** (L3/L4 volumétrique vs L7 applicatif) et donc **choisir la bonne source** (Wireshark vs access logs) — un gain de temps décisif en incident.
- **Analyse de logs à grande échelle** : je maîtrise les commandes shell (`awk`, `cut`, `sort`, `uniq -c`) pour extraire **top URLs, top IPs, distribution des UA, codes de statut** d'un log volumineux en quelques secondes.
- **Distinction DDoS vs pic légitime** : je dispose d'une **grille de critères concrets** (distribution, UA, comportement, géographie, durée) pour éviter de crier au loup et de saturer inutilement l'équipe infrastructure.
- **Détection des attaques applicatives discrètes** : je sais reconnaître un **HTTP flood** (concentration sur une URL, UA uniformes, absence de ressources secondaires) et un **Slowloris** (connexions longues, en-têtes lents) — deux menaces invisibles côté réseau pur.
- **Rôle du SOC dans l'atténuation** : je comprends que le SOC **ne bloque pas** un DDoS lui-même, mais qu'il **qualifie**, **fournit les IOC**, et **mesure l'efficacité** des contre-mesures (CDN, WAF, rate limiting) — une vision réaliste du métier.
- **Valeur pour un employeur** : cette room démontre que je sais traiter une attaque par **déni de service** — un scénario à fort impact business (SLA, image, revenus) — en mobilisant à la fois **logs et réseau**, et en produisant une **qualification argumentée** avec recommandations. C'est exactement ce qu'on attend d'un analyste N1/N2 qui doit alerter, qualifier et escalader vite.

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié