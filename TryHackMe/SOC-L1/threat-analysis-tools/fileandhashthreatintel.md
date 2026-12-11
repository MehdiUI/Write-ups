# File and Hash Threat Intel — Threat Analysis Tools (TryHackMe)

**Catégorie :** Blue Team / SOC / Threat Intelligence  
**Date de complétion :** 10/12/2026  
**Lien :** https://tryhackme.com/room/fileandhashthreatintel  
**Parcours :** [SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

---

## 🎯 Objectif de la room

Appliquer la phase **enrich** du triage SOC à des **artefacts fichier** : transformer un nom de fichier suspect ou un hash SHA256 en renseignement contextuel actionnable. La room couvre trois axes :

- **Heuristiques sur les chemins et noms de fichiers** (double extension, usurpation de binaire système, entropie élevée, masquage).
- **Génération et validation de hashes** (SHA256) comme identifiant unique d’un binaire.
- **Enrichissement via VirusTotal, MalwareBazaar et sandboxes** (Hybrid Analysis) pour extraire un label de menace, une date de première soumission, un verdict vendeur, une technique MITRE ATT&CK et un comportement d’exécution.

Le scénario : L1 analyste chez **TryDaily**, un lot de fichiers suspects remonte de l’EDR, et il faut qualifier chaque échantillon en 60 minutes.

---

## 🧠 Ce que j'ai appris

### La méthodologie : verify → enrich → decide

Le triage SOC suit trois étapes. La room se concentre sur **enrich** :

1. **Verify** : confirmer l’artefact (chemin exact, hash, copie isolée).
2. **Enrich** : interroger les sources de Threat Intel (VirusTotal, MalwareBazaar, sandbox).
3. **Decide** : escalader, bloquer ou classer comme bénin.

Un hash seul ne suffit pas : il faut **croiser plusieurs sources** avant de conclure, car les verdicts vendeurs divergent.

### Heuristiques sur les noms de fichiers

Un nom de fichier n’est pas une preuve, mais un **indice de tradecraft**. Quatre patterns classiques :

| Pattern | Exemple | Pourquoi c’est suspect |
|---|---|---|
| **Double extension** | `payroll.pdf.exe` | Windows masque les extensions par défaut ; l’utilisateur voit `payroll.pdf` |
| **Usurpation de binaire système** | `scvhost.exe` (au lieu de `svchost.exe`) | Exploite la familiarité avec les processus Windows ; à allowlister **par chemin**, pas par nom |
| **Entropie élevée** | `jh8F21.exe` | Nom généré automatiquement → packing ou polymorphisme |
| **Masquage** | `backup-2300.exe` | Imite un fichier métier routine pour baisser la suspicion |

**Chemins à surveiller** : `C:\` (persistance), `C:\Users\Public\` (accès cross-user, évasion de monitoring), `C:\Windows\Temp\` (payloads éphémères), `C:\ProgramData\` (persistance discrète).

### Fondamentaux du hash

Le hash (SHA256 en priorité) est l’**identifiant unique** d’un binaire, indépendant de son nom. Il permet de :

- Partager un IOC sans envoyer le fichier.
- Rechercher une réputation sur VirusTotal / MalwareBazaar.
- Vérifier que l’échantillon analysé est bien celui qui a été détecté.

**Commandes** :
- Windows : `certutil -hashfile bl0gger.exe SHA256` ou `Get-FileHash -Algorithm SHA256`
- Linux : `sha256sum bl0gger.exe`

**Bonne pratique** : hasher l’artefact **tel que rencontré** (zip ou binaire extrait), stocker les hashes en minuscules, et toujours travailler en environnement isolé.

### VirusTotal : ce qu’il faut extraire

VirusTotal agrège plus de 70 moteurs. En triage, on extrait :

- **Score de détection** : ≥ 5 vendeurs réputés = signal significatif.
- **Label de menace** : famille/capacité (ex. `trojan.graftor`).
- **Première soumission** : timeline de l’apparition dans la nature.
- **Techniques MITRE ATT&CK** : directement mappées sur la page du fichier.
- **Relations** : domaines/IPs contactés, fichiers embarqués.
- **Propriétés** : type, taille, timestamp de compilation, entropie.

**Pièges** : un fichier signé peut être malveillant (certificat volé) ; un nouveau sample peut avoir une détection initiale faible — revérifier plus tard.

### MalwareBazaar : cross-validation

MalwareBazaar permet de rechercher un hash (`sha256:<hash>`), de télécharger l’échantillon (en environnement isolé) et de récupérer :

- Le **verdict vendeur** (qui peut diverger de VirusTotal).
- Les **tags de campagne** ou de groupe APT.
- Les **règles YARA** associées, réutilisables pour la détection.

La room illustre un cas où un vendeur (**CyberFortress**) classe un échantillon comme **non malveillant** alors que d’autres sources le flaggent — d’où l’importance de croiser.

### Sandbox (Hybrid Analysis) : comportement et MITRE

La sandbox complète le hash lookup en montrant ce que le fichier **fait** :

- **Process tree** : commandes exécutées (ex. `regsvr32 %WINDIR%\Media\ActiveX.ocx /s` → abus de LOLBin).
- **Processus secondaires** : `werfault.exe` (Windows Error Reporting, souvent déclenché par un crash malveillant).
- **Masquage** : un fichier `payroll.pdf` qui s’exécute sous le nom `svchost.exe`.
- **URL de staging** : `hxxp://121.182.174.27:3000/server.exe`.
- **Indicateurs extraits** : la sandbox peut remonter des centaines de strings d’intérêt (ex. `454` pour `bl0gger`).

---

## 🛠️ Ce que j'ai manipulé

- **VM Windows** (lab TryHackMe) avec les échantillons sur le Desktop : `bl0gger.exe`, `Morse-Code-Analyzer.exe`, `payroll.pdf.exe`, `Challenge.bin.sample`.
- **`certutil`** : génération du hash SHA256 de `bl0gger.exe`.
  - Résultat : `2672b6688d7b32a90f9153d2ff607d6801e6cbde61f509ed36d0450745998d58`.
- **VirusTotal** : lookup du hash `bl0gger`.
  - **Label de menace** : `trojan.graftor` (certains writeups mentionnent aussi `blackmoon`).
  - **Première soumission** : `2025-05-15 12:03:49`.
  - **Technique MITRE** : **DLL Side-Loading**.
- **MalwareBazaar** : cross-référencement de `Morse-Code-Analyzer`.
  - **Vendeur classant non-malveillant** : **CyberFortress**.
- **Hybrid Analysis** : sandbox de `bl0gger.exe`.
  - Tags : `BlackMoon`, `Discovery`, `windows-server-utility`.
  - Commande : `regsvr32 %WINDIR%\Media\ActiveX.ocx /s`.
  - Processus secondaire : `werfault.exe`.
  - URL de staging : `hxxp://121.182.174.27:3000/server.exe`.
- **Analyse de noms de fichiers** : identification de `payroll.pdf.exe` comme **double extension** dans le listing du dossier `CTI Files`.

---

## 📌 Ce que ça m'apporte pour un SOC

- **Triage d’artefact fichier reproductible** : je sais prendre un nom de fichier ou un hash brut et le transformer en renseignement actionnable (label, timeline, MITRE, comportement) en quelques minutes, avec une méthodologie verify → enrich → decide.
- **Heuristiques de nommage** : je repère immédiatement une double extension, une usurpation de binaire système (`scvhost.exe`), un nom à haute entropie ou un masquage métier — sans exécuter le fichier.
- **Cross-validation systématique** : je ne fais pas confiance à un seul verdict. VirusTotal, MalwareBazaar et la sandbox peuvent diverger (ex. CyberFortress vs consensus), et c’est la **convergence** des sources qui fait la solidité d’une conclusion.
- **Mapping MITRE ATT&CK par l’enrichissement** : je peux extraire une technique (ex. `T1574.002` DLL Side-Loading) directement depuis VirusTotal et l’utiliser pour contextualiser une alerte ou alimenter une règle de détection.
- **Lecture de sandbox** : je sais interpréter un process tree, repérer un abus de LOLBin (`regsvr32`), identifier un staging URL et distinguer un processus secondaire légitime (`werfault.exe`) d’un indicateur malveillant.
- **Hygiène DFIR** : je hashe l’artefact tel que rencontré, je stocke les hashes en minuscules, je travaille en environnement isolé et je documente le contexte (où et quand le fichier a été vu).

---

## ✅ Statut

- [x] Room terminée
- [x] Write-up publié