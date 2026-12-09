# Linux Logging for SOC — Linux Security Monitoring (TryHackMe)

**Catégorie :** Blue Team / SOC / Linux Security Monitoring  
**Date de complétion :** 09/12/2026  
**Lien :** https://tryhackme.com/room/linuxloggingforsoc  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Cette room transpose les réflexes de logging Windows vers **Linux**, avec une différence structurelle majeure : **pas d'Event IDs, pas de schéma normalisé**. Les logs sont des fichiers texte sous `/var/log`, et leur format varie selon la distribution. L'objectif est d'apprendre à **exploiter ces sources** pour investiguer une authentification suspecte, une création de compte, une exfiltration ou une reconnaissance réseau — et de comprendre pourquoi `auditd` est indispensable pour la **visibilité runtime** que les logs par défaut ne fournissent pas.

---

## 🧠 Ce que j'ai appris

### Cartographie des logs Linux

Contrairement à Windows, il n'y a pas de « journal central » unique. Les sources sont dispersées et leur **emplacement change selon la distribution** :

| Fichier | Contenu | Équivalent Windows |
|---|---|---|
| **`/var/log/auth.log`** (Debian/Ubuntu) ou **`/var/log/secure`** (RHEL) | Authentification, sudo, création/suppression d'utilisateurs, ouvertures/fermetures de session | Security Log (4624, 4625, 4720…) |
| **`/var/log/syslog`** ou **`/var/log/messages`** | Flux agrégé d'événements système (pas de schéma strict) | System Log |
| **`/var/log/kern.log`** | Messages et erreurs du noyau | — |
| **`/var/log/dpkg.log`** / **`/var/log/apt/`** | Installations de paquets | — |
| **Logs applicatifs** (ex. `nginx/access.log`) | Requêtes web, erreurs applicatives | Application Log |

**Point clé** : ces logs sont en **texte brut**, faciles à lire avec `cat`/`less`, mais **non structurés**. Le travail de l'analyste consiste à **filtrer avec `grep`** pour extraire les lignes pertinentes.

### Authentification : `auth.log` comme point d'entrée

C'est **le fichier le plus important** pour un analyste SOC sur Linux. Il contient les traces d'authentification, les commandes `sudo` et toute la gestion des comptes.

**Requêtes essentielles :**

```bash
# Connexions SSH (succès et échecs)
cat /var/log/auth.log | grep -E 'sshd.*(Accepted|Failed)'

# Sessions ouvertes et fermées
cat /var/log/auth.log | grep -E 'session opened|session closed'

# Création de comptes
cat /var/log/auth.log | grep useradd

# Commandes exécutées avec sudo
cat /var/log/auth.log | grep -E 'COMMAND='
```

Scénario de la room — brute-force SSH : le filtre Failed révèle une IP qui a échoué sur plusieurs utilisateurs : 10.14.94.82. Le filtre useradd montre la création d'un compte xerxes, puis usermod confirme son ajout au groupe sudo. Le filtre COMMAND= permet de tracer les actions élevées — dans l'exemple de la room, l'utilisateur ubuntu utilise sudo pour arrêter l'EDR, vérifier le firewall, puis passer root via sudo su.

Lecture SOC : ces trois signaux — brute-force → création de compte → élévation de privilèges — forment une chaîne de compromission typique. Chaque ligne prise isolément peut être légitime ; c'est leur enchaînement dans le temps qui constitue la preuve.

Logs système et paquets : le contexte
syslog et kern.log fournissent le contexte système : synchronisation NTP, messages noyau, erreurs matérielles. Dans la room :

La synchronisation temporelle cible ntp.ubuntu.com — une information utile pour valider la chronologie d'un incident.

Un message noyau de Yama (module de sécurité Linux) apparaît : "Becoming mindful" — un exemple de message noyau qui peut passer inaperçu dans un flot de logs.

Les logs de paquets (dpkg.log / apt) permettent de dater une installation : la room fait identifier la version de unzip installée, 6.0-28ubuntu4.1. Pour un SOC, une installation de paquet inattendue peut signaler un outil offensif déployé (ex. nmap, netcat).

Bash history : utile mais trompeur
~/.bash_history contient les commandes tapées par un utilisateur, mais la room insiste sur ses limites structurelles :

Les commandes non-interactives ne sont pas enregistrées — cron jobs, scripts, commandes lancées par des services.

Un espace en début de ligne suffit à contourner l'enregistrement (echo "hidden").

Un attaquant peut modifier ou supprimer le fichier — il n'est pas protégé.

Les shells alternatifs (sh, zsh, etc.) ont leur propre historique.

Conséquence : le bash history est un indice, pas une preuve. La room y cache tout de même un flag (THM{note_to_remember}), illustrant que l'attaquant n'est pas toujours prudent — mais un analyste ne doit jamais fonder sa détection uniquement sur ce fichier.

Runtime monitoring : pourquoi auditd est indispensable
Les logs par défaut ne capturent ni la création de processus, ni les modifications de fichiers, ni les appels réseau. C'est un angle mort majeur : un attaquant peut exécuter un binaire, ouvrir un fichier sensible ou scanner le réseau sans laisser de trace dans syslog/auth.log.

La solution : auditd (Audit Daemon), qui journalise les appels système (execve, openat, etc.) dans /var/log/audit/audit.log.

Deux concepts à retenir :

Les règles auditd sont définies dans /etc/audit/rules.d/ et associent une clé (key=) à un type d'événement.

L'outil ausearch formate et filtre les événements — bien plus lisible que cat sur le fichier brut.

Commandes manipulées :

```bash
# Rechercher par clé
ausearch -i -k file_thmsecret
ausearch -i -k proc_wget
```

Scénario de la room — détection d'exfiltration :

La clé file_thmsecret permet de trouver quand secret.thm a été ouvert pour la première fois : 08/13/25 18:36:54.

La clé proc_wget révèle le fichier téléchargé depuis GitHub : naabu_2.3.5_linux_amd64.zip — un scanner de ports (naabu), outil de reconnaissance.

La plage réseau scannée (192.168.50.0/24) n'a pas de clé dédiée : il faut lire les événements auditd bruts (champs PROCTITLE, SYSCALL) pour la retrouver — un exercice qui montre que ausearch par clé ne suffit pas toujours.

Ce que auditd permet de reconstruire
Une fois les événements extraits, l'analyste peut lier les processus grâce aux champs :

pid / ppid — construction de l'arbre de processus.

auid — compte de connexion original (même après sudo su).

uid — utilisateur effectif au moment de l'action.

comm / exe — nom et chemin du binaire exécuté.

C'est ce qui permet de répondre à la question : « Qui a lancé naabu, depuis quel compte, et quel processus parent l'a invoqué ? »

🛠️ Ce que j'ai manipulé
L'ensemble des exercices a été réalisé sur la VM Ubuntu de la room (thm-vm), en ligne de commande.

/var/log/syslog :

Filtre ntp → domaine de synchronisation : ntp.ubuntu.com.

Filtre Yama → message noyau : "Becoming mindful".

/var/log/auth.log :

grep 'Failed' → IP de brute-force SSH : 10.14.94.82.

grep 'useradd' → compte créé : xerxes, puis ajouté au groupe sudo.

grep 'COMMAND=' → séquence : arrêt de l'EDR, vérification du firewall, passage root via sudo su.

Logs de paquets (dpkg.log / apt) : version de unzip : 6.0-28ubuntu4.1.

Bash history : flag extrait de l'historique d'un utilisateur : THM{note_to_remember}.

Appels système : identification de execve comme appel système d'exécution de programme ; confirmation qu'un programme ne peut pas contourner les appels système.

auditd / ausearch :

ausearch -i -k file_thmsecret → première ouverture de secret.thm : 08/13/25 18:36:54.

ausearch -i -k proc_wget → fichier téléchargé : naabu_2.3.5_linux_amd64.zip.

Lecture des événements bruts (sans clé) → plage réseau scannée : 192.168.50.0/24.

📌 Ce que ça m'apporte pour un SOC
Réflexe « fichier → filtre → preuve » : face à une alerte Linux, je sais quel fichier ouvrir (auth.log pour l'authentification, syslog pour le contexte, audit.log pour le runtime) et quel grep appliquer pour extraire la ligne pertinente.

Lecture d'auth.log orientée compromission : je peux repérer une chaîne brute-force → création de compte → ajout à sudo → actions élevées et la documenter avec les valeurs exactes (IP, username, commandes sudo).

Conscience des limites du bash history : je sais que ce fichier est facilement contournable (espace initial, shells alternatifs, scripts) et je ne fonde jamais une détection uniquement dessus — mais je le consulte comme indice complémentaire.

Maîtrise d'auditd et ausearch : je sais configurer une clé, lancer une recherche (ausearch -i -k <key>) et interpréter les champs pid/ppid/auid/comm pour reconstruire une chaîne d'exécution.

Compréhension de l'angle mort runtime : je peux expliquer pourquoi les logs par défaut ne suffisent pas pour détecter une exécution de binaire ou une ouverture de fichier sensible, et pourquoi auditd est le standard de facto sur Linux.

Valeur pour un employeur : cette room démontre que je sais investiguer un serveur Linux avec les outils natifs du SOC (grep, ausearch), sans dépendre d'un agent propriétaire. C'est exactement la compétence attendue pour un analyste qui traitera des alertes sur des serveurs web, des instances cloud ou des conteneurs.

✅ Statut
☑ Room terminée
☑ Write-up publié