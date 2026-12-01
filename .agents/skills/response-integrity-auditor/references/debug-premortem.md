# Module Mode : Debug / Pre-mortem

> Chargé à la demande depuis [SKILL.md](../SKILL.md) lorsque l'utilisateur
> invoque `/response-integrity-auditor` avec les mots-clés `debug` ou
> `pre-mortem`, sur un artefact complexe (> 5 fichiers ou architecture dense),
> ou en fallback mono-agent.

---

## 1. Prérequis & règle d'ordre anti-ancrage

1. **Artefact matérialisé obligatoire** : ce mode s'exécute uniquement sur un
   livrable déjà existant (plan rédigé, fichiers sur disque ou `git diff`). Si
   aucun livrable n'existe encore, rédiger/matérialiser d'abord l'artefact puis
   lancer cet audit dans un second temps (ne jamais auditer un « brouillon
   fantôme »).
2. **Ordre strict d'émission** : générer explicitement les **Passes 1 et 2**
   (et les grilles du module cible) **AVANT** la Passe 3 et **AVANT** le
   **Verdict final** placé en toute fin de réponse.
3. **Ergonomie** : encapsuler les Passes 1 & 2 dans un bloc `<details>` en tête
   de réponse pour garder la synthèse lisible tout en allouant les tokens
   d'audit avant le verdict.

```markdown
<details>
<summary>Audit Debug — Passes 1 & 2 (Assertions, Grilles & Pre-mortem)</summary>

... Passe 1 (top 10–15 assertions) ...
... Grilles du module cible (matrice 1-à-1 et/ou 3 contrôles bug fix) ...
... Passe 2 (2 à 3 scénarios Pre-mortem) ...

</details>

<!-- Passe 3 : Rapport canonique avec Verdict final en dernière ligne -->
```

---

## 2. Passe 1 explicite : Extraction d'assertions (plafonnée)

Extraire les **10 à 15 assertions ou engagements les plus critiques** du
livrable (priorisés par irréversibilité, sécurité et contrats de données) avant
tout jugement. Si le livrable dépasse ce plafond, déclarer explicitement le
périmètre secondaire laissé hors-champ.

| ID | Assertion critique extraite | Statut | Preuve (`fichier:ligne` / outil) ou Manque |
| :--- | :--- | :--- | :--- |
| A1 | `<fait ou engagement atomique>` | `[VÉRIFIÉ]` / `[HYPOTHÈSE]` | `<preuve factuelle ou manque>` |
| A2 | `<fait ou engagement atomique>` | `[VÉRIFIÉ]` / `[HYPOTHÈSE]` | `<preuve factuelle ou manque>` |

- Inclure dans `<details>` la **matrice de traçabilité 1-à-1** (si cible Plan)
  et/ou les **3 contrôles anti-patch cosmétique** (si cible Code/Bug Fix).
- **Règle de sortie** : toute `[HYPOTHÈSE]` sur une étape structurante ou
  irréversible qui ne peut être vérifiée immédiatement par outil est promue
  **`P1`** en Passe 3 (jamais masquée).

---

## 3. Passe 2 explicite : Pre-mortem par scénarios concrets

Construire **2 à 3 scénarios d'échec concrets et séquencés** capables de casser
la proposition en conditions réelles.

> **Interdiction absolue des généralités** (ex. « attention à la sécurité »,
> « prévoir les edge cases »). Chaque scénario doit être reproductible.

Format obligatoire par scénario :

1. **Scénario S1 — `<titre court>`**
   - **Déclencheur / État initial** : `<entrée précise, état DB, concurrence ou config>`
   - **Étape de rupture** : `<localisation exacte dans l'artefact matérialisé>`
   - **Impact réel** : `<bug utilisateur, corruption de données, faille, blocage>`
   - **Réalisme & Sévérité** : `P0` / `P1` / `P2 (Arbitrage métier)` *(ou `Écarté` si déjà protégé par `[VÉRIFIÉ]`)*

*(Sur un petit changement bien couvert, si moins de 2 scénarios réalistes
existent, le constater factuellement plutôt que d'en fabriquer un artificiel.)*

---

## 4. Transition vers la Passe 3

- Appliquer le **Format de sortie canonique** de [SKILL.md](../SKILL.md) avec
  le **Verdict final en dernière section**, strictement déduit de la table
  déterministe sur les **anomalies résiduelles**.
- En auto-audit sur un livrable produit : corriger les `P0`/`P1` vérifiables
  (et ré-ancrer les fichiers modifiés), les tracer en 1 ligne sous
  `Corrigés & ré-ancrés`, conserver explicitement visibles les `[HYPOTHÈSE]`
  critiques non vérifiables (`P1`), et exposer les `P2` en questions fermées.
