# Response Integrity Auditor

> **Audit adversarial, factuel et anti-biais pour plans, architectures, implémentations et correctifs générés par des agents LLM.**

![Standard](https://img.shields.io/badge/Agent_Skills-.agents%2Fskills-blue)
![Architecture](https://img.shields.io/badge/Architecture-Progressive_Disclosure-10b981)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero_(Local--first)-6366f1)
![Format](https://img.shields.io/badge/Format-Markdown_Portable-f59e0b)

---

## Pourquoi ce skill ?

Demander simplement à un LLM de *« relire sa réponse »* ou *« vérifier les erreurs »* échoue souvent à cause de biais mécaniques bien identifiés :

| Biais LLM natif | Ce que ce skill impose à la place |
| :--- | :--- |
| **Lissage d'incertitude** (même ton assuré pour un fait lu et une extrapolation) | Étiquetage obligatoire **`[VÉRIFIÉ]`** vs **`[HYPOTHÈSE]`** avec invalidation dès qu'un fichier est réédité (anti-*stale grounding*). Toute `[HYPOTHÈSE]` critique est promue **`P1`**. |
| **Validation narrative** (relire un texte fluide valide sa cohérence de surface) | **Extraction atomique** des 10–15 assertions les plus critiques avant tout jugement. |
| **Ancrage autorégressif** (annoncer `PASS` en ligne 1 puis minimiser les failles) | **`Verdict final` émis en toute fin de rapport**, piloté par une **table déterministe**. |
| **Patch cosmétique** (`as any`, `?.` aveugle, `try/catch` silencieux) | Protocole bug fix obligatoire : **Cause racine → Rayon d'impact → Test de non-masquage**. |
| **Décisions métier silencieuses** sur les trous de spécification | Séparation stricte **Défaut réversible** vs **Arbitrage métier bloquant (`P2`)** formulé en question fermée. |
| **Biais de confirmation** en auto-review / **Nitpicking gratuit** en review | Mode **Reviewer Agent isolé** (historique coupé, accès *read-only* aux faits) + suppression des `P3` et **droit explicite au verdict `PASS`**. |

---

## Architecture modulaire (*Progressive Disclosure*)

Un méga-prompt de 500 lignes dilue l'attention du modèle. Ce skill suit le pattern **Progressive Disclosure** : seul le noyau [SKILL.md](./.agents/skills/response-integrity-auditor/SKILL.md) (131 lignes) est chargé à l'activation ; les modules spécialisés dans `references/` ne sont lus **qu'à la demande**.

```text
.agents/
└── skills/
    └── response-integrity-auditor/
        ├── SKILL.md                        # Noyau (131 lignes) : 6 invariants, 3 passes, routeur, table des verdicts
        └── references/
            ├── plan-audit.md               # Cible Plan / Spec (67 lignes) : traçabilité 1-à-1, cohérence, arbitrages
            ├── code-fix-audit.md           # Cible Code / Bug Fix (71 lignes) : preuves 1a/1b, anti-patch cosmétique
            ├── debug-premortem.md          # Mode Debug / Pre-mortem (88 lignes) : <details>, assertions, scénarios concrets
            └── reviewer-subagent.md        # Mode Multi-agents (99 lignes) : Reviewer isolé, preuves brutes, fallback
```

### Routage conditionnel à l'exécution

```mermaid
flowchart LR
    A["Activation du skill : SKILL.md (noyau)"] --> B{"Cible auditée ?"}
    B -->|"Plan / Spec"| C["references/plan-audit.md"]
    B -->|"Code / Bug Fix"| D["references/code-fix-audit.md"]
    B -->|"Plan + Code"| CD["Les deux modules cibles"]

    A --> E{"Mode actif (1 seul par audit)"}
    E -->|"1. Demandé explicitement"| F["Mode choisi"]
    E -->|"2. Tâche critique + subagents"| G["references/reviewer-subagent.md"]
    E -->|"3. Complexe (plus de 5 fichiers) / fallback"| H["references/debug-premortem.md"]
    E -->|"4. Courant (défaut)"| I["Standard (aucun module mode)"]
```

---

## Les 3 modes d'exécution

Un seul mode est actif par audit, selon l'ordre de priorité : **mode explicitement demandé** > **Multi-agents** *(si tâche critique et subagents disponibles)* > **Debug / Pre-mortem** > **Standard**.

| Mode | Coût / Latence | Quand l'utiliser | Fonctionnement clé |
| :--- | :--- | :--- | :--- |
| **Standard** *(défaut)* | Faible | Audit ciblé sur un plan ou un diff courant | Grilles cibles en filtres internes, sortie concise, verdict en fin |
| **Debug / Pre-mortem** | Moyen | Invocation `debug` / `pre-mortem`, artefact dense (> 5 fichiers), ou fallback mono-agent | Passes 1 & 2 explicites dans `<details>` (top 10–15 assertions + 2–3 scénarios de rupture concrets) avant le verdict |
| **Multi-agents (Reviewer isolé)** | Élevé | Tâches critiques : sécurité/auth/RLS, migrations DB irréversibles, refactors majeurs | Subagent *read-only* sans historique partagé + modules cibles injectés + logs bruts post-édition + contre-audit borné (max 1 passe sur `P0` ; bascule auto en *Debug* si pas de subagents) |

---

## Sévérité & Table déterministe des verdicts

### Échelle de sévérité
- **`P0` — Bloquant** : contradiction factuelle, bug certain, faille sécurité, perte de données.
- **`P1` — Majeur** : incohérence inter-étapes, *edge case* probable, fix symptomatique, exigence oubliée, ou **`[HYPOTHÈSE]` critique non vérifiée**.
- **`P2` — Arbitrage métier** : exclusivement les choix produit/métier irréversibles non tranchés (toujours formulés en question fermée `Option A` vs `Option B`).
- **`P3` — Nitpick / style** : **omis par défaut** pour garder un rapport à fort signal.

### Décision de verdict (évaluée en fin de rapport sur les anomalies résiduelles)

| Verdict final | Condition exacte |
| :--- | :--- |
| **`BLOQUÉ`** | ≥ 1 `P0` **ou** ≥ 1 `P2` (arbitrage bloquant non tranché) |
| **`PASS AVEC RÉSERVES`** | 0 `P0`, 0 `P2`, mais ≥ 1 `P1` **ou** `Niveau de preuve : Statique uniquement` |
| **`PASS`** | 0 `P0`, 0 `P1`, 0 `P2` **et** preuve `Exécuté (outils)` ou `Ancré (lecture codebase)` |

---

## Installation (Portable & Local-first)

Aucune dépendance, aucun build, aucune clé API.

### Par projet *(recommandé — partageable en équipe via Git)*
Copier le dossier `.agents/skills/response-integrity-auditor/` à la racine de votre projet :

```bash
# Exemple depuis un clone local de ce dépôt
cp -r .agents/skills/response-integrity-auditor /chemin/vers/votre-projet/.agents/skills/
```

> **Compatibilité** : `.agents/skills/` est le chemin standard ouvert Agent Skills et le défaut Antigravity. Le chemin hérité `.agent/skills/` reste également reconnu si votre projet l'utilise déjà.

### En global *(tous vos projets sur la machine)*
Copier le dossier `response-integrity-auditor/` dans `~/.gemini/config/skills/`.

---

## Exemples d'utilisation

### 1. Audit standard d'un plan avant de coder
> *« Review des zones d'ombre et points d'incohérences sur ce plan avant qu'on passe à l'implémentation. »*

### 2. Audit transparent avec pre-mortem (`Debug / Pre-mortem`)
> *« `/response-integrity-auditor` mode debug — Vérifie ce correctif, sa cause racine et son rayon d'impact sur toute la codebase. »*

### 3. Audit indépendant sur tâche à haut risque (`Multi-agents Reviewer isolé`)
> *« `/response-integrity-auditor` en mode Reviewer isolé sur cette migration DB et les politiques RLS. »*

### Aperçu du format de sortie canonique

```markdown
### Périmètre & Niveau de preuve
- **Mode** : Standard
- **Niveau de preuve** : Exécuté (outils)
- **Périmètre vérifié** : `src/actions/billing.ts`, `prisma/schema.prisma`, `tsc --noEmit` (code 0)

### Anomalies détectées *(résiduelles)*
| Sévérité | Localisation | Constat & Preuve (`[VÉRIFIÉ]`/`[HYPOTHÈSE]`) | Action recommandée |
| :--- | :--- | :--- | :--- |
| P1 | `src/actions/billing.ts:48` | `[VÉRIFIÉ]` Absence de clé d'idempotence sur le handler QStash : un retry peut déclencher un double débit. | Persister `eventId` avec contrainte `UNIQUE` avant la mutation. |

### Verdict final : PASS AVEC RÉSERVES
0 `P0` et 0 `P2`, mais 1 `P1` majeur résiduel sur l'idempotence webhook.
```

---

## Conception validée par *dogfooding*

La v2 de ce skill a été auditée et durcie avec son propre protocole **Multi-agents (Reviewer isolé)** sur des subagents en lecture seule sans historique partagé :
- **Passe 1 (v1 → v2)** : détection et résolution d'une contradiction `P0` (Invariant 1 vs masquage `P2`), suppression d'une commande slash fantôme, déplacement du verdict en fin de rapport, ajout de la table déterministe et injection des modules cibles au Reviewer.
- **Contre-audit (v2)** : validation des 6 fichiers (`0 P0`, `0 P2`), puis résolution et ré-ancrage des 3 derniers `P1` (verdict résiduel vs corrigé, intégrité des preuves brutes transmises au Reviewer, exclusivité/priorité des modes).
