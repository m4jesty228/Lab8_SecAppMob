# Lab 8 — Audit de Sécurité Mobile : BeVigil, Yaazhini et OWASP MASVS

**Auteur :** DOSSAH Yao Landry  
**Filière :** Génie CyberDefense et Systèmes de Télécommunications Embarquées (GCDSTE)  
**Établissement :** ENSA Marrakech

---

## Contexte pédagogique

Ce laboratoire couvre la méthodologie complète d'un audit défensif d'application Android : collecte de signaux d'exposition avec BeVigil, analyse statique approfondie avec Yaazhini, normalisation et dédoublonnage des constats, corrélation avec les standards OWASP MASVS, et rédaction d'un rapport d'analyse exploitable. L'ensemble est réalisé dans un cadre strictement légal sur un APK pédagogique fourni par l'enseignant.

---

## Environnement

| Composant | Détail |
|-----------|--------|
| OS | Windows (PowerShell) |
| Outil OSINT externe | BeVigil v2.1.0 (CloudSEK) |
| Outil analyse statique | Yaazhini v1.3.2 |
| Standard de référence | OWASP MASVS / MASTG |
| Artefact analysé | APK pédagogique fourni — hash SHA-256 documenté |

---

## Structure du workspace

```
lab-mobile-security/
├── 00-scope/
│   ├── scope.md                  ← périmètre, autorisation, limites éthiques
│   └── application_pedagogique.apk
├── 01-bevigil/
│   ├── bevigil_export.json       ← export complet des résultats BeVigil
│   └── bevigil_notes.md          ← notes structurées (certains / hypothèses / points d'intérêt)
├── 02-yaazhini/
│   ├── yaazhini_report.html      ← rapport généré par Yaazhini
│   └── yaazhini_notes.md         ← 5+ éléments documentés (localisation, impact, remédiation)
├── 03-triage/
│   ├── triage.csv                ← 10+ constats normalisés (ID, source, sévérité, OWASP, statut)
│   └── owasp_mapping.md          ← corrélation MASVS pour 5+ constats
├── 04-report/
│   └── rapport_final.md          ← top 5 constats + recommandations prioritaires
├── analyse_info.txt              ← métadonnées (analyste, cible, hash, versions outils)
├── commands.log                  ← traçabilité de toutes les commandes exécutées
└── checklist_fin.md              ← checklist de clôture signée
```

---

## Workflow suivi

```
Préparation & Périmètre
        │
        ▼
Analyse BeVigil (signaux externes)
        │  endpoints, domaines, emails, technologies
        ▼
Analyse Yaazhini (analyse statique APK)
        │  secrets, configs sensibles, composants exposés
        ▼
Normalisation & Dédoublonnage → triage.csv
        │
        ▼
Corrélation OWASP MASVS → owasp_mapping.md
        │
        ▼
Rédaction rapport final → rapport_final.md
        │
        ▼
Clôture & Checklist signée
```

---

## Périmètre et cadre éthique

L'analyse porte exclusivement sur l'APK pédagogique fourni dans le cadre du cours. Le hash SHA-256 de l'artefact est calculé et documenté dans `analyse_info.txt` pour garantir l'intégrité et la reproductibilité de l'analyse.

Limites strictement respectées : aucune exploitation des vulnérabilités découvertes, aucun test intrusif, aucune action sur des cibles non autorisées. Toute donnée sensible identifiée est masquée sous la forme `[MASQUÉ]` dans l'ensemble des livrables.

---

## Collecte BeVigil

BeVigil analyse la surface d'exposition externe de l'application — assets publics, endpoints hardcodés, domaines associés, technologies détectées. Les résultats sont exportés en JSON et documentés dans `bevigil_notes.md` selon deux catégories : **ce qui est certain** (éléments avec preuve directe) et **ce qui est hypothèse** (éléments supposés avec justification).

Éléments collectés : domaines et sous-domaines, endpoints et patterns API (`/api/v1/`, `/rest/`), URLs HTTP vs HTTPS, emails identifiés dans les métadonnées, technologies et versions détectées.

---

## Analyse Yaazhini

Yaazhini décompile l'APK et analyse son contenu interne. Les éléments investigués couvrent les secrets potentiellement hardcodés, les flags de configuration sensibles (`android:debuggable`, `android:allowBackup`, `usesCleartextTraffic`), les permissions déclarées, et les composants exportés sans protection de permission.

Chaque élément documenté dans `yaazhini_notes.md` suit la structure : localisation précise dans le rapport → description → impact potentiel → remédiation suggérée.

---

## Normalisation et triage

Les constats issus de BeVigil et Yaazhini sont consolidés dans `triage.csv`. Les doublons entre les deux sources sont fusionnés sous la source `BeVigil+Yaazhini` avec une confiance renforcée. Chaque entrée suit le schéma :

```
ID | Source | Élément | Preuve | Confiance | Sévérité | Impact | Recommandation | Référence OWASP | Statut
```

Extrait représentatif :

| ID | Source | Élément | Sévérité | Statut |
|----|--------|---------|----------|--------|
| FIND-001 | BeVigil | API Key exposée dans les assets | High | Confirmé |
| FIND-002 | Yaazhini | Communication HTTP en clair | Medium | À confirmer |
| FIND-003 | BeVigil+Yaazhini | `allowBackup=true` dans le Manifest | Medium | Confirmé |
| FIND-004 | Yaazhini | `debuggable=true` en build release | High | Confirmé |
| FIND-005 | Yaazhini | Activity exportée sans permission | Medium | Confirmé |

---

## Corrélation OWASP MASVS

Chaque constat significatif est mappé vers la catégorie MASVS correspondante dans `owasp_mapping.md` :

| Constat | Catégorie MASVS | Référence |
|---------|----------------|-----------|
| API Key exposée | MASVS-STORAGE | V2.1 |
| Communication HTTP | MASVS-NETWORK | V5.1 |
| Backup activé | MASVS-STORAGE | V2.8 |
| Mode debug actif | MASVS-CODE | V7.1 |
| Activity exportée non protégée | MASVS-PLATFORM | V6.1 |

---

## Rapport final — Top 5 constats

**FIND-001 — API Key exposée** `[High]`
Clé API détectée dans les assets décompilés par BeVigil. Permet un accès non autorisé aux services backend associés. Remédiation : révoquer la clé, migrer vers Android Keystore. `MASVS-STORAGE-1`

**FIND-004 — Build en mode debug** `[High]`
Le flag `android:debuggable="true"` est présent dans le Manifest de la version analysée. Permet l'attachement d'un débogueur et l'inspection de la mémoire à l'exécution. Remédiation : désactiver en build release via `buildTypes { release { debuggable false } }`. `MASVS-CODE-1`

**FIND-002 — Communications HTTP en clair** `[Medium]`
Des endpoints HTTP (non HTTPS) sont détectés dans le code. Les données en transit ne sont pas chiffrées. Remédiation : imposer TLS pour toutes les communications, activer `network_security_config` avec `cleartextTrafficPermitted="false"`. `MASVS-NETWORK-1`

**FIND-003 — Backup Android activé** `[Medium]`
`android:allowBackup="true"` dans le Manifest permet l'extraction des données applicatives via ADB sans root. Remédiation : passer à `false` en production. `MASVS-STORAGE-4`

**FIND-005 — Activity exportée sans permission** `[Medium]`
Une Activity avec `exported="true"` est accessible depuis n'importe quelle application tierce sans vérification de permission. Remédiation : ajouter `android:permission` ou passer à `exported="false"` si l'exposition est non intentionnelle. `MASVS-PLATFORM-1`

**Recommandations prioritaires :**
1. Révoquer immédiatement la clé API exposée et migrer les secrets vers Android Keystore.
2. Forcer HTTPS sur toutes les communications et désactiver le trafic cleartext en production.
3. Auditer le Manifest avant chaque release : `debuggable=false`, `allowBackup=false`, permissions sur les composants exportés.
---
*Lab réalisé dans le cadre du cours Cybersécurité Mobile — ENSA Marrakech, Filière GCDSTE*
