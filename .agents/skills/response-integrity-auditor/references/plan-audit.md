# Module Cible : Audit de Plan, Architecture & Spécification

> Chargé à la demande depuis [SKILL.md](../SKILL.md) lorsque l'artefact audité
> est un plan d'implémentation, une architecture ou une spécification technique.

---

## 1. Matrice de traçabilité 1-à-1 (Anti-oubli & Anti-scope-creep)

Confronter au plan les **10 à 15 exigences/contraintes les plus critiques** du
prompt ou du projet (priorisées par irréversibilité, sécurité et contrats de
données ; mentionner tout périmètre secondaire non couvert). Ne pas fusionner
deux exigences sur la même ligne.

| # | Exigence initiale / Contrainte | Statut | Localisation | Écart / Remarque |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `<exigence atomique>` | `Couverte` / `Partielle` / `Manquante` / `Contredite` | `Étape X` | `<détail factuel>` |

- **Affichage** : en **Mode Standard** et **Mode Multi-agents**, cette matrice
  sert de filtre interne (seuls les écarts apparaissent dans la table
  d'anomalies) ; en **Mode Debug / Pre-mortem**, elle est rendue explicitement
  dans `<details>`.
- Toute exigence `Manquante` ou `Contredite` → minimum **`P1`**.
- Tout ajout non demandé introduisant un risque, un coût ou un changement de
  contrat (*scope creep*) → **`P1`** (ou **`P2`** si un choix produit est requis).

---

## 2. Audit de cohérence inter-étapes

Vérifier les coutures entre les sections du plan :

1. **Contrats de données** : les noms de fichiers, tables/colonnes DB, payloads
   API, types et variables d'environnement cités à l'étape A correspondent-ils
   strictement à ceux consommés à l'étape B ?
2. **Ordre & dépendances** : aucune étape ne dépend d'un artefact (migration,
   variable `.env`, type généré, endpoint) créé seulement à une étape ultérieure ?
3. **Ancrage codebase (`[VÉRIFIÉ]` vs `[HYPOTHÈSE]`)** : chaque fichier, hook,
   middleware, table ou dépendance supposée « déjà en place » a-t-il été vérifié
   dans le dépôt ? Toute `[HYPOTHÈSE]` non vérifiée sur une étape irréversible
   est promue **`P1`**.

---

## 3. Classification des trous de spécification

Classer chaque point non spécifié dans l'une des deux catégories :

| Catégorie | Critères | Action obligatoire |
| :--- | :--- | :--- |
| **Défaut réversible** | Facile à modifier sans migration lourde ni perte de données (libellé UI, constante interne, helper local). | Trancher de façon cohérente avec le repo et le déclarer en 1 ligne. **Ne bloque pas l'exécution.** |
| **Arbitrage bloquant (`P2`)** | Impact irréversible ou sensible : **sécurité/permissions**, **modèle de données/migration**, **contrat API public**, **coût/facturation**, **suppression de données**, **UX structurante**. | **Interdiction de trancher en silence.** Remonter en section `Arbitrages métier bloquants (P2)` sous forme de question fermée (`Option A` vs `Option B`). |

---

## 4. Contrôle du cycle de vie & mise en production

Ne remonter que les points réellement applicables au contexte :

- **Données existantes & rétrocompatibilité** : que deviennent les lignes déjà
  en base ou les sessions/clients actifs pendant et après déploiement ?
- **Rollback & échec partiel** : si l'étape N échoue après l'étape N-1
  (ex. écriture DB OK puis appel externe KO), l'état reste-t-il cohérent ?
- **Configuration & secrets** : nouvelles variables `.env`, permissions,
  webhooks ou règles d'accès (RLS, CORS, auth) explicitement prévus ?
- **Critère de fin objectif** : le plan inclut-il une vérification déterministe
  (typecheck, test, scénario de contrôle) prouvant que la tâche est terminée ?
