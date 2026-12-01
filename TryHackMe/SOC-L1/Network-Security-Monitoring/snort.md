# Snort — Network Security Monitoring (TryHackMe)

**Catégorie :** Blue Team / SOC / Network Security Monitoring  
**Date de complétion :** 01/12/2026  
**Lien :** https://tryhackme.com/room/snort  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Cette room introduit **Snort**, le NIDS/NIPS open-source de référence, et couvre son utilisation pratique pour la **détection en temps réel**, l'**analyse de fichiers pcap** et l'**identification d'anomalies**. Elle combine théorie (modes de fonctionnement, architecture interne, syntaxe des règles) et pratique (sniffing live, écriture de règles personnalisées, investigation de captures). C'est une compétence fondamentale pour tout analyste SOC amené à travailler avec des IDS/IPS.

---

## 🧠 Ce que j'ai appris

### Qu'est-ce que Snort ?

Snort est un **système de détection et de prévention d'intrusion réseau (NIDS/NIPS)** open-source, basé sur des règles, développé par Martin Roesch et maintenu par la communauté ainsi que par l'équipe **Cisco Talos**[reference:0]. Il peut fonctionner selon **quatre modes principaux**[reference:1] :

| Mode | Rôle | Usage typique |
|---|---|---|
| **Sniffer** | Affiche les paquets en temps réel sur la console (comme tcpdump) | Débogage rapide, visualisation de trafic |
| **Packet Logger** | Enregistre les paquets sur disque (pcap / ASCII) | Analyse offline, forensic |
| **NIDS** | Détection passive par règles, génération d'alertes | Supervision réseau |
| **Inline IPS** | Blocage actif du trafic malveillant (drop/reject) | Prévention en temps réel |

### Architecture interne

Snort s'appuie sur une chaîne de traitement claire[reference:2] :
1. **Packet Decoder** — capture et normalise les paquets.
2. **Preprocessors** — réassemblage, heuristiques protocolaires (ex. détection de flux, normalisation HTTP).
3. **Detection Engine** — applique les règles/signatures aux paquets.
4. **Logging & Alerting** — écrit les alertes dans le format configuré.
5. **Output Plugins** — exporte vers fichier, syslog, base de données, etc.

### Syntaxe d'une règle Snort

Une règle se compose de deux parties : **Rule Header** et **Rule Options**[reference:3].

**Format général :**
action protocol src_ip src_port -> dst_ip dst_port (options)

- **Actions** : `alert`, `log`, `pass`, `drop`, `reject`[reference:4].
- **Options courantes** :
  - `msg` — message de l'alerte
  - `sid` — identifiant unique de la règle
  - `rev` — révision de la règle
  - `content` — chaîne à rechercher dans le payload
  - `nocase` — insensible à la casse
  - `id` — identifiant IP (utile pour tester des captures)

**Exemple concret manipulé dans la room :**
alert icmp any any <> any any (msg: "ICMP Packet Found with IP id:35369"; id:35369; sid: 1000001; rev:1;)

Cette règle déclenche une alerte sur tout paquet ICMP dont l'IP ID est `35369`[reference:5].

### Commandes CLI essentielles

| Commande | Effet |
|---|---|
| `snort -V` | Affiche la version et le build number[reference:6] |
| `snort -c /etc/snort/snort.conf -T` | **Teste** la configuration et le chargement des règles[reference:7] |
| `snort -v -i eth0` | Mode sniffer verbeux sur l'interface `eth0`[reference:8] |
| `snort -dev -l .` | Mode packet logger dans le répertoire courant[reference:9] |
| `snort -dev -K ASCII -l .` | Logging ASCII lisible par IP[reference:10] |
| `snort -c /etc/snort/snort.conf -q -r capture.pcap -A console -n 10` | Lecture d'un pcap avec règles, alertes console, limite à 10 paquets[reference:11] |
| `snort -c /etc/snort/snort.conf -q -Q --daq afpacket -i eth0:eth1 -A console` | Mode **IPS inline** (drop) avec deux interfaces[reference:12] |

### Écriture de règles IDS (HTTP, FTP, ICMP)

La room propose des exercices de **création de règles** pour différents protocoles. J'ai notamment travaillé sur :
- Une règle **ICMP** basée sur l'IP ID (`id:35369`) — a généré **216 alertes** sur le fichier `task9.pcap`[reference:13].
- Des règles **HTTP** et **FTP** pour détecter des patterns spécifiques dans le payload.

### Configuration (`snort.conf`)

Les paramètres clés du fichier de configuration incluent[reference:14] :
- **`HOME_NET`** — définit le réseau interne à protéger.
- **`EXTERNAL_NET`** — définit l'extérieur.
- **Règles, plugins, mécanismes de détection, actions par défaut et paramètres de sortie** — tout est centralisé dans ce fichier. Il est possible d'avoir plusieurs configurations, mais une seule est utilisée à l'exécution[reference:15].

---

## 🛠️ Ce que j'ai manipulé

L'ensemble des exercices a été réalisé sur la **VM Ubuntu** fournie par la room, dans le dossier `~/Desktop/Task-Exercises/`.

- **Vérification de version** : `sudo snort -V` → **build number 149**[reference:16].
- **Test de configuration** :
  - `sudo snort -c /etc/snort/snort.conf -T` → **4151 règles** chargées[reference:17].
  - `sudo snort -c /etc/snort/snortv2.conf -T` → **1 règle** chargée[reference:18].
- **Exercice pratique (`./.easy.sh`)** : exécution du script d'introduction → retour `Too Easy!`[reference:19].
- **Sniffing live** : utilisation du **traffic-generator.sh** pour générer du trafic vers l'interface Snort et observer les paquets en temps réel[reference:20].
- **Écriture de règle ICMP** : création d'une règle avec `id:35369`, puis exécution sur `task9.pcap` → **216 alertes** détectées[reference:21].
- **Analyse de pcap** : lecture de fichiers de capture avec `-r`, affichage des alertes en console avec `-A console`, et limitation du nombre de paquets avec `-n`.
- **Modes Sniffer et Packet Logger** : manipulation des options `-v`, `-d`, `-e`, `-X` pour afficher différentes couches, et `-l` / `-K ASCII` pour l'enregistrement sur disque[reference:22].

---

## 📌 Ce que ça m'apporte pour un SOC

- **Maîtrise d'un IDS/IPS de référence** : Snort est l'un des outils les plus déployés en entreprise. Savoir le configurer, écrire des règles et lire ses alertes est une compétence directement exploitable en SOC.
- **Compréhension de la chaîne de détection** : je sais comment un paquet est décodé, prétraité, confronté aux règles et transformé en alerte — ce qui m'aide à diagnostiquer les faux positifs et à tuner les signatures.
- **Écriture de règles** : je peux créer des règles personnalisées (ICMP, HTTP, FTP, TCP) avec les options essentielles (`msg`, `sid`, `rev`, `content`, `id`), et les tester sur des captures réelles.
- **Différence IDS vs IPS** : je comprends que l'IDS **détecte** passivement, tandis que l'IPS **bloque** activement en mode inline — une distinction cruciale pour choisir le bon déploiement selon le contexte.
- **Investigation offline** : je maîtrise les commandes `-r` / `-A console` / `-n` pour rejouer des pcaps avec des règles et analyser des incidents passés.
- **Valeur pour un employeur** : cette room démontre que je ne me limite pas à *regarder* du trafic — je sais **écrire la logique de détection**, la tester, et l'expliquer. C'est exactement ce qu'on attend d'un analyste SOC N1/N2 qui doit faire vivre un IDS au quotidien.

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié