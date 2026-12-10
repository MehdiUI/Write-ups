# Cyber Threat Intelligence — SOC Level 1 (TryHackMe)

**Catégorie :** Blue Team / SOC / Threat Intelligence  
**Date de complétion :** 10/12/2026  
**Lien :** https://tryhackme.com/module/cyber-threat-intelligence  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Le module **Cyber Threat Intelligence** du parcours SOC Level 1 apprend à transformer des **données brutes** (IP, hash, URL) en **renseignement actionnable** pour le SOC. Il couvre la définition de la CTI, ses classifications (stratégique, technique, tactique, opérationnelle), son cycle de vie (direction, collecte, traitement, analyse, diffusion, feedback), les sources (internes, communautaires, externes) et les standards d'échange (**STIX/TAXII**). La partie pratique introduit les outils OSINT (**VirusTotal, AbuseIPDB, URLhaus, urlscan.io, Talos**), la rédaction de règles **YARA**, et les plateformes **MISP** et **OpenCTI** pour gérer et partager du renseignement structuré. Les rooms **Friday Overtime** et **Trooper** mettent en situation réelle avec des investigations CTI complètes[reference:0][reference:1].

---

## 🧠 Ce que j'ai appris

### Data → Information → Intelligence

La distinction est fondamentale en CTI et directement applicable au triage SOC :

| Couche | Définition | Exemple concret | Action L1 |
|---|---|---|---|
| **Data** | Observable brut, non traité | `45.155.205.3:443` | Capturer l'artefact |
| **Information** | Data + faits (WHOIS, first-seen) | IP enregistrée chez Hetzner, vue le 14/07/2023 | Enregistrer les attributs |
| **Intelligence** | Information analysée avec un « et alors ? » | IP = C2 actuel de BumbleBee → bloquer immédiatement | Escalader ou supprimer |

Le rôle de l'analyste L1 est de **remonter cette chaîne** : enrichir un artefact jusqu'à ce qu'il devienne actionnable, ou démontrer qu'il ne le sera jamais[reference:2][reference:3].

### Les classifications de la CTI

- **Stratégique** : tendances de haut niveau pour la décision business (risque, secteurs ciblés).
- **Technique** : preuves et artefacts d'attaque (IOC) utilisés par l'IR pour construire une baseline.
- **Tactique** : TTPs de l'adversaire, mappés à **MITRE ATT&CK**.
- **Opérationnelle** : motivations et intentions spécifiques d'un attaquant.

En L1, on manipule principalement le **Technique** (IOC), on observe le **Tactique** (TTPs) et on alimente l'**Opérationnel**[reference:4][reference:5].

### Le cycle de vie de la CTI

1. **Direction** : définir les objectifs (actifs critiques, risques, questions auxquelles répondre).
2. **Collecte** : rassembler les données depuis les sources internes, communautaires et externes.
3. **Traitement** : normaliser, dédupliquer, structurer.
4. **Analyse** : corréler, contextualiser, produire du renseignement.
5. **Diffusion** : partager au bon format, à la bonne audience.
6. **Feedback** : mesurer l'utilité et ajuster.

### Les sources de CTI

- **Interne (priorité maximale)** : télémétrie SIEM, EDR, boîte phishing, rapports d'IR.
- **Communautaire** : forums ouverts, dark web, ISACs sectoriels.
- **Externe** : flux commerciaux et open-source (AbuseIPDB, URLhaus, Talos, VirusTotal), rapports publics (Mandiant, Recorded Future, Palo Alto Unit 42).

### Les types d'indicateurs et leur enrichissement

| Indicateur | Exemple | Premiers outils d'enrichissement |
|---|---|---|
| **IPv4/IPv6** | `45.155.205.3` | WHOIS (ASN, date d'allocation), VirusTotal Relations, Shodan |
| **Domaine/FQDN** | `malicious-updates[.]net` | WHOIS (âge), passive DNS (SecurityTrails), urlscan.io |
| **URL** | `hxxp://malicious-updates[.]net/login` | URLhaus, urlscan.io, Any.Run (réseau désactivé) |
| **Hash de fichier** | `e99a18c4...` | VirusTotal, Hybrid-Analysis, MalShare |
| **Adresse email** | `attacker@...` | MXToolbox (headers), HIBP |
| **Artefact local** (registre, host) | Clé Run suspecte | Sigma, prévalence EDR, KB éditeur |

**Règle d'or** : garder un « lookup launcher » pré-rempli pour gagner de précieuses secondes par alerte[reference:6].

### Feeds vs Plateformes

- **Feeds** : flux d'indicateurs planifiés (CSV, JSON, STIX/TAXII). À curer attentivement pour éviter la **fatigue des faux positifs**.
- **Plateformes** (MISP, OpenCTI) : stockage structuré, enrichissement, relations entre entités, permissions. Utiliser la plateforme comme **source unique de vérité** et ingérer les feeds progressivement[reference:7].

### STIX et TAXII

- **STIX** : langage standard, lisible par machine, pour représenter les menaces (groupes, campagnes, indicateurs, relations).
- **TAXII** : protocole de transport pour échanger du STIX via HTTPS.

Ces standards permettent d'automatiser l'échange de renseignement entre organisations et outils[reference:8].

### Outils pratiques du module

- **VirusTotal** : réputation multi-AV, relations, comportement sandbox.
- **AbuseIPDB** : réputation d'adresses IP.
- **URLhaus** : URLs malveillantes, distribution de malware.
- **urlscan.io** : analyse et screenshot d'URL, graphe de comportement.
- **Talos Intelligence** : réputation Cisco, catégorisation web et email.
- **Any.Run** : sandbox interactive pour analyse dynamique.
- **YARA** : règles de correspondance de motifs pour identifier et classer des malwares (hash, strings, en-têtes PE).
- **OpenCTI** : plateforme open-source de gestion de CTI structurée en STIX 2.1.
- **MISP** : plateforme de partage d'indicateurs et de renseignement entre organisations.

---

## 🛠️ Ce que j'ai manipulé

- **Enrichissement d'indicateurs** : IP via WHOIS/VirusTotal/Shodan, domaines via passive DNS et urlscan.io, hashes via VirusTotal et Hybrid-Analysis, URLs via URLhaus et Any.Run.
- **Rédaction de règles YARA** : création de règles de correspondance (chaînes, conditions, métadonnées) pour détecter des familles de malware.
- **Plateformes CTI** : exploration de **MISP** (création d'événements, attributs, partage) et **OpenCTI** (entités STIX, relations, graphe de connaissances).
- **Rooms scénarisées** :
  - **Friday Overtime** : investigation CTI complète à partir d'un scénario d'attaque, avec utilisation d'OSINT et de MITRE ATT&CK.
  - **Trooper** : analyse d'un rapport sur un groupe APT (Tropic Trooper) via OpenCTI et le navigateur ATT&CK, identification des TTPs et des attack patterns associés.
- **Mapping MITRE ATT&CK** : association des comportements observés à des IDs de techniques (`T1110.003` pour le brute force SSH, `T1055` pour l'injection de processus, etc.)[reference:9].

---

## 📌 Ce que ça m'apporte pour un SOC

- **Triage enrichi par le contexte** : je ne me contente plus de « cette IP est suspecte » ; je peux répondre à « qui est derrière, quel comportement passé, que faire maintenant » et escalader avec des preuves.
- **Maîtrise du cycle Data → Intelligence** : je sais prendre un IOC brut, l'enrichir méthodiquement et le transformer en décision actionnable — ou démontrer qu'il n'est pas pertinent.
- **Stack OSINT opérationnelle** : je connais les outils standards (VirusTotal, AbuseIPDB, URLhaus, urlscan.io, Talos, Any.Run) et je sais lequel utiliser pour chaque type d'indicateur.
- **YARA et détection de malware** : je peux écrire des règles de correspondance pour classifier des échantillons et alimenter des recherches Threat Hunting.
- **Plateformes CTI** : je comprends le rôle de MISP et OpenCTI dans la gestion et le partage de renseignement structuré (STIX/TAXII), et je peux m'y intégrer dans une équipe.
- **Vision stratégique et tactique** : je sais distinguer les quatre classifications de CTI et je peux communiquer avec des audiences différentes (L1, L2, management) au bon niveau de détail.
- **Réflexe « source unique de vérité »** : je ne duplique pas les indicateurs entre un tableur et un SIEM ; je pousse vers une plateforme CTI comme MISP/OpenCTI pour garantir cohérence et partage.

---

## ✅ Statut

- [x] Module terminé
- [x] Write-up publié