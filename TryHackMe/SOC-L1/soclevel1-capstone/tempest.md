# Tempest — SOC Level 1 Capstone (TryHackMe)

**Catégorie :** Blue Team / SOC / Incident Response & DFIR  
**Date de complétion :** 11/12/2026  
**Lien :** https://tryhackme.com/room/tempestincident  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

La room **Tempest** est le **capstone** du parcours SOC Level 1. Elle simule une investigation d'**Incident Response (IR)** complète sur un poste Windows compromis (`benimaru-TEMPEST`), à partir de trois artefacts : `capture.pcapng` (trafic réseau), `sysmon.evtx` (logs Sysmon) et `windows.evtx` (journaux de sécurité Windows). L'objectif n'est pas de « trouver un flag » mais de **reconstruire la chaîne d'attaque de bout en bout** — de l'accès initial via un document malveillant jusqu'à la persistance et l'élévation de privilèges — en corrélant les sources et en produisant un récit exploitable. C'est l'exercice le plus proche d'une mission réelle de L2/IR de tout le parcours.

---

## 🧠 Ce que j'ai appris

### La méthodologie IR en 7 phases

La room structure l'investigation en phases qui suivent le cycle de vie d'une intrusion :

1. **Preparation** — vérification d'intégrité des artefacts et outillage.
2. **Initial Access** — identification du document malveillant et de l'hôte compromis.
3. **Initial Access Stage 2** — payload de second stage et établissement du C2.
4. **C2 Traffic Analysis** — analyse du trafic réseau et du payload.
5. **Discovery** — reconnaissance interne par l'attaquant.
6. **Privilege Escalation** — abus de privilèges et C2 élevé.
7. **Persistence** — création de comptes et mécanismes de persistance.

Cette structure est directement réutilisable pour **n'importe quelle investigation IR** en SOC.

### Preparation : vérification d'intégrité et outillage

Avant toute analyse, il faut **confirmer que les artefacts n'ont pas été modifiés**. La room fournit trois fichiers dont les hashes SHA256 sont connus :

| Artefact | SHA256 |
|---|---|
| `capture.pcapng` | `CB3A1E6ACFB246F256FBFEFDB6F494941AA30A5A7C3F5258C3E63CFA27A23DC6` |
| `sysmon.evtx` | `665DC3519C2C235188201B5A8594FEA205C3BCBC75193363B87D2837ACA3C91F` |
| `windows.evtx` | `D0279D5292BC5B25595115032820C978838678F4333B725998CFE9253E186D60` |

**Outils utilisés** : EvtxECmd (conversion `.evtx` → CSV), Timeline Explorer (analyse chronologique), SysmonView (visualisation des processus), Wireshark (analyse réseau), Brim (analyse de trafic), VirusTotal (vérification de hashes).

### Phase 1 — Accès initial : le document malveillant

L'alerte du SOC indique qu'un fichier `.doc` a été téléchargé via `chrome.exe` et a exécuté une chaîne de commandes.

**Investigation** :
- Filtrage de `sysmon.evtx` sur **Event ID 11** (File Create) avec le mot-clé `doc` → **`free_magicules.doc`**.
- Filtrage sur **Event ID 1** (Process Create) pour retrouver le PID du processus qui a ouvert le document : **PID 496**, processus parent **`WinWord.exe`**.
- Utilisateur et machine compromis : **`benimaru-TEMPEST`**.

**Mécanisme d'exploitation** : le document exploite **CVE-2022-30190 (Follina)** via `msdt.exe`, qui exécute une commande encodée en Base64. Le décodage révèle un payload PowerShell qui télécharge `update.zip` depuis `phishteam.xyz` et l'extrait dans le dossier **Startup** de l'utilisateur — une persistance classique (**T1547.001**).

### Phase 2 — Payload de second stage et persistance

Le payload de stage 2 est un binaire `first.exe`, téléchargé via `certutil` et stocké dans `C:\Users\Public\Downloads\first.exe`.

**Commande d'exécution** :