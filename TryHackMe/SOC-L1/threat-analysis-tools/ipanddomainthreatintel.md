# IP and Domain Threat Intel — Threat Analysis Tools (TryHackMe)

**Catégorie :** Blue Team / SOC / Threat Intelligence  
**Date de complétion :** 11/12/2026  
**Lien :** https://tryhackme.com/room/ipanddomainthreatintel  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Appliquer la phase **enrich** du triage SOC à des **indicateurs d'infrastructure** : une IP ou un domaine isolé, sans hash de fichier associé. L'approche diffère de l'analyse de fichier : au lieu d'un SHA256, on pivote sur la **géolocalisation**, les **ASN**, les **bannières de services exposés** (Shodan/Censys), les **enregistrements DNS** et la **transparence des certificats** (crt.sh) pour déterminer si une connexion est un trafic SaaS routinier ou un beacon d'attaquant. Sept artefacts sont à trier (deux domaines, trois IP, et leurs relations) avec recommandation d'action et date d'expiration.

---

## 🧠 Ce que j'ai appris

### Verify → Enrich → Decide appliqué à l'infrastructure

Le runbook reste le même, mais l'enrichissement change de nature[reference:0] :

- **Verify** : confirmer l'artefact (domaine ou IP) et le contexte de l'alerte (email de phishing, log proxy sortant).
- **Enrich** : croiser plusieurs sources pour répondre à trois questions — **qui possède** (WHOIS/RDAP), **où est hébergé** (géolocalisation, ASN), **que fait-il** (bannières de services, DNS, certificats).
- **Decide** : qualifier (bénin, suspect, malveillant) et recommander une action **avec une date d'expiration** (blocage temporaire vs définitif).

Un domaine ou une IP seul ne dit rien : c'est la **convergence** de plusieurs attributs qui permet de trancher.

### Pourquoi le DNS est central en SOC

Le DNS est le point de passage obligé de toute résolution de nom, et donc l'une des **sources d'alerte les plus précoces** : un domaine suspect apparaît dans les logs bien avant qu'un hash de payload ne soit connu[reference:1]. Les attaquants enregistrent, configurent et abandonnent des domaines rapidement ; le rôle du L1 est de transformer un domaine brut en **artefact contextualisé** : propriétaire, IPs de résolution, fréquence de changement, comportement de CDN ou d'infrastructure jetable.

### Les enregistrements DNS à extraire en priorité

| Enregistrement | Ce qu'il révèle | Signal d'alerte |
|---|---|---|
| **A / AAAA** | IP(s) de résolution | Plusieurs A records qui alternent entre réseaux différents → rotation rapide suspecte |
| **NS** | Nameservers autoritaires | NS récemment changés ou fournisseur inhabituel → infrastructure fraîchement montée |
| **MX** | Serveurs de messagerie | MX configuré alors que le domaine prétend être un service web → incohérence |
| **TXT** | SPF, DKIM, vérifications | SPF absent ou mal configuré → risque accru en contexte email |
| **SOA** | Autorité de zone, contact | Contact absent ou générique → faible légitimité |

### Géolocalisation et ASN : enrichir sans surinterpréter

- **Géolocalisation** : utile pour **élever la priorité**, pas comme contrôle principal. Un serveur en Russie n'est pas malveillant en soi ; un serveur dans un pays incohérent avec le secteur d'activité de l'entreprise mérite une investigation plus poussée[reference:2].
- **ASN** : l'Autonomous System Number relie plusieurs IPs sous une même organisation. Deux IPs apparemment sans lien peuvent appartenir au même ASN et donc à la même infrastructure d'attaque. Inversement, une IP hébergée chez un grand CDN (Cloudflare, Akamai) peut masquer l'origine réelle[reference:3].

### Bannières de services (Shodan / Censys)

Un scan de bannières révèle ce qui **écoute réellement** sur l'IP : version de serveur web, services exposés, certificats TLS. C'est un complément essentiel à la géolocalisation : une IP « propre » géographiquement peut exposer un service vulnérable ou un panneau d'administration mal configuré, ce qui change la décision de blocage.

### RDAP : le WHOIS structuré

**RDAP** (Registration Data Access Protocol) remplace progressivement le WHOIS classique en fournissant les mêmes données (propriétaire, dates, contacts) dans un format **structuré et lisible par machine**. En triage, on en extrait :

- La **date d'enregistrement** : une IP enregistrée il y a quelques semaines est plus suspecte qu'un bloc alloué depuis 2010.
- Les **rôles des entités** (administratif, technique) : utiles pour savoir à qui s'adresser en cas d'abus.
- Le **pays** et l'**ASN** : pour recouper avec d'autres sources.

### Transparence des certificats (crt.sh)

Le log de transparence des certificats permet de retrouver **tous les certificats émis pour un domaine**, y compris des sous-domaines oubliés ou des domaines apparentés. C'est un pivot puissant pour découvrir l'infrastructure réelle derrière un CDN, ou pour identifier des domaines frères créés par le même attaquant.

### Qualifier une IP / un domaine : la matrice de décision

| Combinaison d'attributs | Qualification probable |
|---|---|
| IP récente + ASN inconnu + service exposé inhabituel (panneau admin, RDP) | **Suspect** → blocage temporaire, escalade L2 |
| Domaine récent + NS récents + SPF absent + MX configuré sur un service web | **Phishing probable** → blocage + analyse de la campagne |
| IP ancienne + ASN CDN connu + bannière standard (nginx) + réputation propre | **Bénin probable** → surveillance, pas de blocage |
| IP appartenant au même ASN qu'une IP déjà bloquée | **Corrélation** → étendre le blocage à l'ASN ou à la plage |

---

## 🛠️ Ce que j'ai manipulé

- **Scénario** : sept artefacts à trier (domaines `advanced-ip-sccanner[.]com` et un second non détaillé, IPs `166[.]1[.]160[.]118`, `64[.]31[.]63[.]194`, `69[.]197[.]185[.]26`, `85[.]188[.]1[.]133`), issus d'emails de phishing et de logs proxy sortants[reference:4].
- **Lookup DNS** : `nslookup.io` / `dnschecker.org` pour extraire les enregistrements A, NS, MX, TXT et SOA du domaine suspect.
- **RDAP** (`client.rdap.org`) : recherche de l'IP `64[.]31[.]63[.]194` → date d'enregistrement, entité `NOC2791-ARIN` avec rôles **Administrative** et **Technical**, pays **France**, ASN **AS136258**[reference:5].
- **Shodan / Censys** : scan de bannières pour identifier les services exposés sur les IPs suspectes.
- **crt.sh** : recherche de certificats émis pour le domaine afin de découvrir des sous-domaines ou des domaines apparentés.
- **VirusTotal** : vérification de la réputation des IPs et des domaines (relations, historique).
- **Defanging** : conversion systématique des IPs et domaines en format inoffensif (`hxxp[://]advanced-ip-sccanner[.]com`, `64[.]31[.]63[.]194`) avant documentation.

### Artefacts clés identifiés (defanged)

| Artefact | Attribut extrait | Source |
|---|---|---|
| `advanced-ip-sccanner[.]com` | A records : `172[.]67[.]189[.]143`, `104[.]21[.]9[.]202` (Cloudflare) | Rapport DNS / nslookup[reference:6] |
| `advanced-ip-sccanner[.]com` | NS : `jaziel[.]ns[.]cloudflare[.]com`, `summer[.]ns[.]cloudflare[.]com` | DNS NS lookup[reference:7] |
| `64[.]31[.]63[.]194` | Enregistrement : `12/27/2010, 3:51:03 PM` UTC ; Pays : France ; ASN : `AS136258` | RDAP[reference:8] |
| `64[.]31[.]63[.]194` | Rôles entité : Administrative, Technical | RDAP |

---

## 📌 Ce que ça m'apporte pour un SOC

- **Triage d'infrastructure reproductible** : je sais prendre une IP ou un domaine isolé et le transformer en renseignement actionnable (propriétaire, hébergement, services exposés, réputation) en suivant une séquence verify → enrich → decide.
- **Lecture DNS opérationnelle** : je connais le rôle de chaque type d'enregistrement (A/AAAA, NS, MX, TXT, SOA) et je sais lesquels extraire en priorité selon le contexte (email vs web vs proxy).
- **Géolocalisation sans biais** : je comprends que la géolocalisation est un **enrichissement de priorité**, pas un critère de blocage. Un serveur à l'étranger n'est pas malveillant ; c'est l'**incohérence** avec le contexte qui compte.
- **Corrélation par ASN** : je sais utiliser l'ASN pour relier des IPs apparemment distinctes à une même infrastructure, et étendre un blocage à une plage plutôt qu'à une IP unique.
- **Pivot par certificats** : avec crt.sh, je peux découvrir des sous-domaines ou des domaines frères qu'un attaquant n'a pas exposés dans l'alerte initiale.
- **Décision documentée avec expiration** : je ne me contente pas de « bloquer » ; je qualifie (bénin / suspect / malveillant), je justifie par les attributs collectés, et je fixe une **date de revue** pour éviter les blocages permanents non réévalués.
- **Complémentarité avec File & Hash Threat Intel** : cette room termine la trilogie Threat Intel du parcours SOC L1 (Intro CTI → File & Hash → IP & Domain) et me donne une couverture complète des trois grands types d'IOC : fichier, hash, infrastructure.

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié