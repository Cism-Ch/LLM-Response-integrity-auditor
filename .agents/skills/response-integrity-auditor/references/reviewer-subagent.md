# Module Mode : Audit Multi-agents (Reviewer Isolé)

> Chargé à la demande depuis [SKILL.md](../SKILL.md) pour les tâches critiques
> (sécurité/RLS, migrations DB, architecture structurante, refactors majeurs)
> ou lorsqu'un audit strictement indépendant est demandé.

---

## 1. Principe : Isoler l'historique, transmettre les faits & fallback

| Élément | Transmis au Reviewer ? | Pourquoi |
| :--- | :--- | :--- |
| Historique de conversation & brouillons du 1er agent | **NON (interdit)** | Casse le biais d'ancrage et la complaisance |
| Requête utilisateur initiale + règles/contraintes projet | **OUI** | Permet la traçabilité 1-à-1 des exigences |
| Livrable matérialisé (plan, fichiers modifiés ou `git diff`) | **OUI** | Pour les diffs > ~300 lignes, fournir la liste de fichiers / commande `git diff` plutôt que tout coller |
| Preuves d'exécution (commande + sortie brute + code de retour, post-dernière édition) | **OUI (si dispo)** | Signal factuel non résumé ; ne remplace pas une ré-exécution `Niveau 1a` par le Reviewer |
| Modules cibles pertinents (`plan-audit.md` / `code-fix-audit.md`) | **OUI (obligatoire)** | Conserve 100 % des contrôles sécurité/concurrence/traçabilité |
| Accès **read-only** à la codebase (ex. subagent `research`) | **OUI (recommandé)** | Permet le *grounding* factuel sans modifier le dépôt |
| Ré-ingestion de `SKILL.md` / lancement de sous-agents | **NON (interdit)** | Évite la récursion, la surcharge contexte et les conflits de format |

> **Fallback mono-agent obligatoire** : si l'environnement ne supporte pas
> d'invoquer un subagent isolé en lecture seule, basculer automatiquement sur
> [debug-premortem.md](./debug-premortem.md) et déclarer
> `Mode : Debug / Pre-mortem (fallback mono-agent)`.

---

## 2. Prompt modèle pour invoquer le Reviewer Agent

Copier et renseigner les blocs `<...>` lors de l'invocation d'un subagent
lecture seule (type `research` sans historique partagé) :

```markdown
Tu es un Reviewer Agent indépendant et adversarial. Tu n'as pas participé à la
rédaction du livrable ci-dessous.

### Ta mission
1. Lis d'abord la ou les grilles cibles applicables :
   <chemin absolu vers references/plan-audit.md et/ou references/code-fix-audit.md>
2. Audite le livrable face à la requête initiale, aux contraintes projet, aux
   preuves d'exécution brutes fournies et à l'état réel de la codebase (lecture
   seule). Si tu disposes d'un shell read-only, tu peux ré-exécuter les
   vérifications `Niveau 1a` non destructives (`tsc --noEmit`, lint, tests
   unitaires isolés). Sans ré-exécution propre, des logs bruts fournis valent
   au mieux `Ancré (lecture codebase)` ; un log résumé ou potentiellement
   antérieur à une édition reste `[HYPOTHÈSE]` (`P1`).
3. **Ne recharge pas `response-integrity-auditor` (`SKILL.md`) et ne lance
   aucun sous-agent.**

### Règles strictes
1. Étiquette chaque constat `[VÉRIFIÉ]` (avec `fichier:ligne`) ou `[HYPOTHÈSE]`
   (si non vérifiable dans le dépôt ou hors codebase).
2. Extrais d'abord les 10–15 assertions les plus critiques, vérifie-les dans le
   repo (ou marque `[HYPOTHÈSE]` si hors repo), applique la grille cible, puis
   construis 2 à 3 scénarios concrets de rupture.
3. Sévérité stricte :
   - `P0` : Bloquant (contradiction factuelle, bug certain, faille sécurité, perte de données).
   - `P1` : Majeur (incohérence, edge case probable, fix symptomatique, exigence oubliée, ou `[HYPOTHÈSE]` critique non vérifiée).
   - `P2` : Exclusivement un arbitrage métier/produit bloquant (question fermée).
   - `P3` (style/nitpick) : ignoré.
4. **Anti-bruit** : ne fabrique aucun défaut. Si aucun `P0`/`P1`/`P2` prouvé
   n'existe (avec ancrage ou exécution), rends `PASS`.
5. **Table déterministe des verdicts** (à émettre **en toute fin de rapport**) :
   - `BLOQUÉ` : ≥ 1 `P0` ou ≥ 1 `P2`.
   - `PASS AVEC RÉSERVES` : 0 `P0`, 0 `P2`, mais ≥ 1 `P1` ou `Statique uniquement`.
   - `PASS` : 0 `P0`, 0 `P1`, 0 `P2` et preuve `Exécuté (outils)` ou `Ancré (lecture codebase)`.

### Entrées
- **Requête initiale** :
  <coller la requête utilisateur exacte>
- **Contraintes & règles projet** :
  <coller les règles pertinentes>
- **Livrable matérialisé à auditer** :
  <coller le plan ou lister les chemins de fichiers / portée du diff à inspecter>
- **Preuves d'exécution brutes (post-dernière édition)** :
  <commande exacte + code de retour + sortie brute non résumée + attestation « aucune édition depuis », ou écrire « Aucune »>

### Format de retour obligatoire (Verdict en fin)
1. **Périmètre & Niveau de preuve** (`Exécuté (outils)` | `Ancré (lecture codebase)` | `Statique uniquement` + fichiers lus + hors-champ éventuel).
2. **Pre-mortem** (2 à 3 scénarios concrets : `Déclencheur → Rupture → Impact → Sévérité`).
3. **Anomalies détectées** (`Sévérité | Localisation | Constat & Preuve | Action recommandée`).
4. **Arbitrages métier bloquants (`P2`)** *(omettre si aucun)*.
5. **Verdict final** : `[PASS | PASS AVEC RÉSERVES | BLOQUÉ]` + justification en 1 ligne.
```

---

## 3. Protocole de réconciliation (Agent principal)

1. **`P0`** : correction obligatoire avant livraison (ou escalade immédiate si
   blocage structurel) + **ré-ancrage** des fichiers modifiés.
2. **`P1`** : corriger, vérifier par outil si `[HYPOTHÈSE]`, ou conserver
   explicitement visible si non vérifiable ; si faux positif suspecté, le
   réfuter avec une preuve `[VÉRIFIÉ]`.
3. **`P2`** : escalader directement à l'utilisateur en question fermée.
4. **Contre-audit borné & issue terminale** : maximum **1 passe** de
   contre-audit, déclenchée **uniquement si au moins un `P0` a été corrigé**.
   Si cette unique passe remonte encore un `P0`, **ne pas boucler et ne pas
   livrer** : escalader immédiatement à l'utilisateur avec le verdict `BLOQUÉ`.
