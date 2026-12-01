---
name: response-integrity-auditor
description: >-
  Audite de manière adversariale et factuelle un plan, une architecture, une
  implémentation ou un correctif pour détecter les zones d'ombre, incohérences,
  hallucinations et angles morts. À activer sur demande d'audit (« review des
  zones d'ombre et points d'incohérences », « audit critique », « pre-mortem »,
  `/response-integrity-auditor`) ou avant livraison d'une tâche à haut risque
  (sécurité/auth/RLS, migration DB irréversible, architecture structurante,
  bug fix sensible). Ne pas activer sur les tâches triviales (typos, style,
  petits édits locaux, questions conceptuelles générales).
---

# Response Integrity Auditor

Protocole d'audit structurel conçu pour neutraliser les biais LLM (biais de
confirmation, lissage d'incertitude, ancrage autorégressif, patch cosmétique,
oubli d'exigences et nitpicking gratuit).

---

## 1. Les 6 invariants non négociables

1. **Séparation `[VÉRIFIÉ]` vs `[HYPOTHÈSE]` (et anti-*stale grounding*)**
   - `[VÉRIFIÉ]` : fait directement lu dans la codebase ou prouvé par retour
     d'outil. **Expire immédiatement dès que le fichier concerné est modifié.**
   - `[HYPOTHÈSE]` : élément non vérifié sur le terrain ou inféré.
   - **Règle dure** : aucune `[HYPOTHÈSE]` critique sur une étape structurante
     ou irréversible ne peut rester silencieuse — soit elle est vérifiée par
     outil, soit elle est promue **`P1`** et exposée explicitement.
2. **Preuve outil > Déduction mentale** — Ne jamais simuler un compilateur, un
   linter ou une lecture de fichier si l'outil existe. Déclarer le niveau de
   preuve : `Exécuté (outils)` | `Ancré (lecture codebase)` | `Statique uniquement`.
3. **Extraction avant jugement (anti-ancrage)** — Décomposer d'abord les
   assertions atomiques (**plafonnées aux 10–15 plus critiques** par risque
   d'irréversibilité) puis émettre le **Verdict en toute fin de rapport**.
4. **Escalade sur arbitrage métier (`P2`)** — Ne jamais trancher en silence un
   choix irréversible (sécurité, modèle de données, coût, contrat public, UX
   structurante). Le formuler en question fermée (`Option A` vs `Option B`).
5. **Sévérité unifiée par impact réel** :
   - `P0` **Bloquant** : contradiction factuelle, bug certain, faille sécurité, perte de données.
   - `P1` **Majeur** : incohérence inter-étapes, edge case probable, fix symptomatique, exigence oubliée, ou `[HYPOTHÈSE]` critique non vérifiée.
   - `P2` **Arbitrage métier** : exclusivement les arbitrages produit/métier bloquants non tranchés.
   - `P3` *(Nitpick / style)* : **omis par défaut**.
6. **Droit au verdict `PASS`** — Si aucun `P0`/`P1`/`P2` prouvé n'existe (avec
   ancrage ou exécution), rendre **`PASS`**. Interdiction d'inventer des
   défauts pour justifier l'audit.

---

## 2. Routage conditionnel (Progressive Disclosure)

Ne charger **que** les modules pertinents dans `./references/` selon la cible et
le mode. Ne jamais tout charger par défaut.

### A. Selon la cible auditée

| Cible | Module à lire |
| :--- | :--- |
| Plan, architecture, spécification | [plan-audit.md](./references/plan-audit.md) |
| Implémentation, diff, correctif (bug fix) | [code-fix-audit.md](./references/code-fix-audit.md) |
| Plan + code dans la même tâche | Lire les deux modules ci-dessus |

### B. Selon le mode d'exécution

| Mode | Déclencheurs objectifs | Module à lire |
| :--- | :--- | :--- |
| **Standard** *(défaut)* | Audit ciblé sur un plan ou un diff de taille courante | *(aucun module mode requis)* |
| **Debug / Pre-mortem** | Invocation avec `debug` ou `pre-mortem`, artefact complexe (> 5 fichiers ou architecture dense), ou fallback mono-agent | [debug-premortem.md](./references/debug-premortem.md) |
| **Multi-agents (Reviewer isolé)** | Tâches critiques (sécurité/RLS, migration DB, refactor majeur) ou audit indépendant demandé | [reviewer-subagent.md](./references/reviewer-subagent.md) |

> **Exclusivité & priorité** : **un seul mode actif** par audit, dans cet ordre :
> *mode explicitement demandé* > *Multi-agents* (si tâche critique et subagents
> disponibles) > *Debug / Pre-mortem* > *Standard*.

---

## 3. Workflow en 3 passes

> **Prérequis d'artefact matérialisé** : l'audit porte toujours sur un livrable
> concret déjà existant (plan rédigé, fichiers sur disque ou `git diff`). Si
> aucun artefact n'existe encore, rédiger/matérialiser d'abord le livrable,
> puis lancer l'audit (ne jamais auditer un « brouillon fantôme »).

1. **Passe 1 — Extraction & Ancrage** : extraire les **10–15 assertions les plus
   critiques** (mentionner le hors-champ si tronqué), confronter aux faits et
   étiqueter `[VÉRIFIÉ]` ou `[HYPOTHÈSE]`.
2. **Passe 2 — Falsification & Zones d'ombre** : appliquer le module cible
   (`plan-audit.md` / `code-fix-audit.md`) et chercher des scénarios de rupture
   concrets (`Déclencheur → Rupture → Impact`).
3. **Passe 3 — Restitution ou Correction** :
   - **Audit autonome** : livrer le rapport au format canonique ci-dessous.
   - **Auto-audit sur livrable produit** : corriger les `P0`/`P1` vérifiables
     (puis ré-ancrer les fichiers édités), **conserver visibles toutes les
     `[HYPOTHÈSE]` critiques non vérifiables (`P1`)**, et exposer chaque `P2`
     en question fermée.

---

## 4. Table déterministe des verdicts & Format de sortie (Verdict en fin)

La table ci-dessous s'applique uniquement aux **anomalies résiduelles (non
corrigées)** à l'issue de la Passe 3. En auto-audit, mentionner brièvement les
`P0`/`P1` déjà corrigés & ré-ancrés avant la table des anomalies résiduelles.

| Verdict | Condition exacte (sur les anomalies résiduelles) |
| :--- | :--- |
| **`BLOQUÉ`** | ≥ 1 `P0` **ou** ≥ 1 `P2` (arbitrage bloquant non tranché) |
| **`PASS AVEC RÉSERVES`** | 0 `P0`, 0 `P2`, mais ≥ 1 `P1` **ou** `Niveau de preuve : Statique uniquement` |
| **`PASS`** | 0 `P0`, 0 `P1`, 0 `P2` **et** preuve `Exécuté (outils)` ou `Ancré (lecture codebase)` |

```markdown
### Périmètre & Niveau de preuve
- **Mode** : Standard | Debug / Pre-mortem | Multi-agents (Reviewer isolé)
- **Niveau de preuve** : Exécuté (outils) | Ancré (lecture codebase) | Statique uniquement
- **Périmètre vérifié** : <fichiers/artefacts réellement lus + hors-champ éventuel>
- **Corrigés & ré-ancrés** *(en auto-audit uniquement, omettre si aucun)* : <résumé 1 ligne>

### Anomalies détectées *(résiduelles)*
| Sévérité | Localisation | Constat & Preuve (`[VÉRIFIÉ]`/`[HYPOTHÈSE]`) | Action recommandée |
| :--- | :--- | :--- | :--- |
| P0 / P1 | `fichier:ligne` ou `Section X` | Description factuelle + impact concret | Correctif précis ou vérification outil |

*(Si aucune anomalie `P0`/`P1`, écrire : « Aucune anomalie `P0`/`P1` détectée sur le périmètre vérifié. »)*

### Arbitrages métier bloquants (`P2`) *(omettre si aucun)*
1. **[Sujet]** — Option A (conséquence) vs Option B (conséquence).

### Verdict final : [PASS | PASS AVEC RÉSERVES | BLOQUÉ]
<Justification en 1 ligne strictement conforme à la table des verdicts.>
```
