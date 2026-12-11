# ItsyBitsy — SIEM Triage for SOC (TryHackMe)

**Catégorie :** Blue Team / SOC / SIEM & Threat Hunting  
**Date de complétion :** 11/12/2026  
**Lien :** https://tryhackme.com/room/itsybitsy  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Mettre en pratique l'investigation **ELK** (Elasticsearch/Kibana) sur un scénario réaliste de **C2 (Command & Control)** : un utilisateur du service RH, `Browne`, est suspecté d'une communication malveillante détectée par l'IDS. Seuls les **logs de connexion HTTP** d'une semaine sont disponibles, ingérés dans l'index `connection_logs`. La room demande de retrouver l'IP de l'utilisateur compromis, d'identifier le **binaire Windows légitime détourné** (LOLBin) pour télécharger un fichier, de repérer le **service légitime abusé comme C2** (Pastebin), d'extraire l'URL complète et le fichier accédé, puis de récupérer le flag caché. L'ensemble se fait **sans endpoint ni logs processus** : uniquement à partir du trafic réseau.

---

## 🧠 Ce que j'ai appris

### La leçon centrale : le volume n'est pas le risque

Le dataset contient **1 482 événements** pour mars 2022, dont la grande majorité provient d'une seule IP (`192.166.65.52`) — probablement un proxy ou une passerelle de sortie d'entreprise. L'IP malveillante (`192.166.65.54`) ne représente qu'une **poignée d'événements** (2 GET), mais c'est elle qui porte l'activité C2. La room illustre un piège classique : **l'activité la plus dangereuse n'est pas la plus bruyante**. L'analyste doit filtrer par comportement, pas par volume.

### Méthodologie de threat hunting sur logs HTTP

1. **Délimiter la période** : filtrer sur mars 2022 dans Kibana (`Discover`), vérifier le nombre total d'événements.
2. **Identifier les IPs sources** : ajouter `source_ip` en colonne, repérer les IPs uniques. Deux ressortent : `.52` (majoritaire) et `.54` (minoritaire).
3. **Filtrer sur l'IP suspecte** : appliquer un filtre sur `192.166.65.54` et inspecter les événements restants.
4. **Lire le `user_agent`** : c'est le champ qui trahit l'outil utilisé. Ici, `bitsadmin` — un binaire Windows légitime.
5. **Lire le champ `host`** : il révèle le domaine de destination (`pastebin.com`).
6. **Reconstruire l'URL complète** : combiner `host` et `url.path` pour obtenir `pastebin.com/yTg0Ah6a`.
7. **Accéder au contenu** : ouvrir l'URL (en environnement isolé) pour identifier le fichier (`secret.txt`) et extraire le flag.

### bitsadmin : le LOLBin qui ressemble à une mise à jour Windows

`bitsadmin.exe` est un outil Microsoft signé qui gère les transferts via le service **BITS** (*Background Intelligent Transfer Service*). Il est présent sur toutes les machines Windows, whitelisté par la plupart des EDR, et son trafic réseau **ressemble à celui de Windows Update**. Les attaquants l'abusent pour télécharger des payloads sans déposer d'exécutable suspect — une technique **Living Off the Land** (LOLBin) classique.

Le `user_agent` **`bitsadmin`** est la signature directe : chaque client HTTP doit s'identifier, et BITS expose son nom dans ce champ. C'est un **champ à fort signal** : la plupart des entreprises n'ont qu'une poignée de `user_agent` légitimes dans leur trafic normal.

### Pastebin comme canal C2

Pastebin est un service légitime de partage de texte, **quasiment jamais bloqué par les firewalls**. Les attaquants y publient des instructions encodées, des payloads ou des clés, puis les récupèrent via des requêtes HTTP GET qui se fondent dans le trafic web banal. L'URL `pastebin.com/yTg0Ah6a` contenait le fichier `secret.txt` avec le flag de la room.

### Les réponses aux questions (avec artefacts)

| Question | Réponse | Source dans Kibana |
|---|---|---|
| Nombre d'événements en mars 2022 | **1482** | Filtre de temps sur mars 2022 |
| IP de l'utilisateur suspect | **192.166.65.54** | Colonne `source_ip` (filtrage après exclusion de `.52`) |
| Binaire Windows légitime utilisé | **bitsadmin** | Champ `user_agent` sur les 2 GET |
| Service de fichiers utilisé comme C2 | **pastebin.com** | Champ `host` |
| URL complète du C2 | **pastebin.com/yTg0Ah6a** | Combinaison `host` + `url.path` |
| Fichier accédé | **secret.txt** | Contenu de la page Pastebin |
| Flag | **`THM{***redacted***}`** | Contenu de `secret.txt` (masqué conformément aux règles TryHackMe) |

> **Note sur le nombre d'événements** : selon les write-ups, la valeur varie entre **1468** et **1482** (la différence provient probablement des bornes exactes du filtre de temps). La valeur attendue par la room est **1482**.

---

## 🛠️ Ce que j'ai manipulé

- **Kibana `Discover`** : index `connection_logs`, filtre de temps sur **mars 2022** (puis `Last 5 years` pour le périmètre global), ajout de colonnes (`source_ip`, `user_agent`, `host`, `url.path`).
- **Requêtes KQL** (implicites ou explicites) :
  - Filtre temporel `@timestamp` sur `2022-03-01` → `2022-03-31`.
  - `source_ip: "192.166.65.54"` pour isoler les événements de l'utilisateur suspect.
  - Inspection des 2 événements restants (méthode HTTP `GET`), lecture de `user_agent`, `host` et `url.path`.
- **Analyse de trafic HTTP** : distinction entre l'IP majoritaire (`.52`, probablement un proxy) et l'IP minoritaire (`.54`, l'utilisateur compromis).
- **Threat Intelligence** : vérification de `192.166.65.54` sur VirusTotal pour confirmer l'association à une infrastructure C2 liée à `bitsadmin`.
- **Accès contrôlé à Pastebin** : ouverture de `pastebin.com/yTg0Ah6a` (en environnement isolé) pour lire `secret.txt` et récupérer le flag.
- **Extraction d'IOC** : `192.166.65.54`, `pastebin.com`, `pastebin.com/yTg0Ah6a`, `secret.txt`, `user_agent: bitsadmin`.

---

## 📌 Ce que ça m'apporte pour un SOC

- **Threat hunting sur logs HTTP** : je sais investiguer un C2 à partir des seuls logs de connexion, sans endpoint ni processus, en filtrant par IP puis en lisant `user_agent`, `host` et `url.path` — une compétence directement applicable quand l'EDR n'est pas déployé ou que les logs processus manquent.
- **Détection de LOLBins** : je reconnais `bitsadmin` comme un binaire légitime abusé pour le transfert de fichiers, et je sais que le champ `user_agent` est un **signal à fort pouvoir discriminant** pour repérer ce type d'abus.
- **Reconnaissance de Pastebin comme C2** : je comprends pourquoi les services légitimes (Pastebin, GitHub, Discord, Telegram) sont prisés des attaquants et pourquoi il faut surveiller les accès sortants vers ces domaines, même s'ils ne sont pas malveillants en soi.
- **Piège du volume** : je ne me laisse plus distraire par l'IP qui génère 99 % du trafic ; je cherche l'anomalie **comportementale** (un `user_agent` inattendu, un `host` inhabituel, une requête GET isolée) plutôt que l'anomalie de volume.
- **Corrélation multi-champs** : je combine `source_ip`, `user_agent`, `host` et `url.path` pour reconstruire une URL de C2 complète et extraire un IOC actionnable, plutôt que de m'arrêter à un seul champ.
- **Escalade documentée** : je peux produire un rapport d'escalade L2 avec les IOC (IP, domaine, URL, nom de fichier) et la technique MITRE ATT&CK associée (`T1197` — BITS Jobs, `T1102` — Web Service pour le C2 via Pastebin).
- **Complémentarité avec les rooms SIEM** : après *Alert Triage With Splunk* et *Alert Triage With Elastic*, ItsyBitsy consolide mon autonomie sur Kibana dans un scénario de threat hunting pur, sans alertes pré-formatées à suivre.

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié