# Module Cible : Audit de Code, Implémentation & Correctif (Bug Fix)

> Chargé à la demande depuis [SKILL.md](../SKILL.md) lorsque l'artefact audité
> est du code produit, un diff ou un correctif de bug.

---

## 1. Hiérarchie des preuves & sûreté d'exécution (Tools > Intuition)

Prioriser les vérifications objectives dans cet ordre strict en distinguant les
commandes sûres des commandes à effets de bord :

1. **Niveau 1a — Vérifications non destructives (sûres en audit autonome)** :
   `tsc --noEmit`, linter en lecture seule, tests unitaires isolés en mémoire.
2. **Niveau 1b — Commandes à effets de bord (`build`, tests d'intégration DB/réseau)** :
   en audit autonome, **ne pas exécuter sans accord utilisateur** si la commande
   écrit sur disque ou touche une base/API ; réutiliser les logs d'exécution
   déjà disponibles ou basculer au Niveau 2 en le signalant.
3. **Niveau 2 — Lecture directe de la codebase (`Ancré`)** : lire les fichiers
   modifiés, imports, types réels, schémas DB et appelants directs.
4. **Niveau 3 — Déduction statique (`Statique uniquement`)** : dernier recours
   si aucun outil/fichier n'est accessible (plafonne le verdict à `PASS AVEC RÉSERVES`).

> **Règles dures** : ne jamais affirmer « le code compile » ou « les tests
> passent » sans avoir exécuté la commande et lu sa sortie brute (en mode
> Reviewer isolé sans ré-exécution propre, une sortie brute transmise plafonne
> le niveau de preuve à `Ancré`, et un log résumé ou potentiellement périmé
> reste `[HYPOTHÈSE]` → `P1`). Tout `[VÉRIFIÉ]` **expire dès qu'un fichier
> concerné est réédité** (ré-ancrer après modification).

---

## 2. Protocole anti-patch cosmétique (Obligatoire pour tout Bug Fix)

Tout correctif doit passer ces 3 contrôles. Un échec = **`P0`** ou **`P1`**.

1. **Chaîne causale vérifiée**
   - `Symptôme observé` → `Cause racine prouvée ([VÉRIFIÉ])` → `Mécanisme du fix`.
   - *Alerte rouge* : un fix sans cause racine identifiée déplace souvent le bug.
2. **Rayon d'impact (Blast Radius)**
   - Quels autres fichiers, composants, routes ou appelants consomment le même
     contrat ou reproduisent exactement le même pattern défectueux ?
   - Le fix casse-t-il un invariant attendu par un appelant tiers ?
3. **Test de non-masquage**
   - Traquer les **cache-misère** : `as any`, `@ts-ignore`, `?.` aveugle sur une
     valeur qui ne devrait jamais être `undefined`, `try/catch` vide ou fallback
     silencieux propageant une donnée corrompue en aval.

- **Affichage** : en **Mode Standard** et **Mode Multi-agents**, inclure 1 ligne
  de chaîne causale dans `Périmètre & Niveau de preuve` et ne lister que les
  échecs dans la table d'anomalies ; en **Mode Debug / Pre-mortem**, détailler
  les 3 contrôles dans `<details>`.

---

## 3. Contrôle des angles morts d'implémentation

Ne remonter que les risques **concrètement déclenchables** dans le code audité
(chaque anomalie doit citer `fichier:ligne` + scénario de déclenchement) :

- **Atomicité & chemin d'erreur** : effets de bord multiples sans transaction,
  rollback ou compensation (ex. DB modifiée mais upload/job/email échoué).
- **Concurrence & idempotence** : double-clic, retries webhook/queue, requêtes
  parallèles pouvant créer des doublons ou des *race conditions*.
- **Cas limites de données** : `null`/`undefined`, tableaux/chaînes vides,
  fuseaux horaires, limites de pagination ou gros volumes.
- **Sécurité & périmètre d'accès** : validation d'entrées côté serveur, contrôle
  d'authentification/autorisation (IDOR, RLS), fuite de champs sensibles vers le
  client, vérification de signature sur les webhooks.
- **Cycle de vie & état** : invalidation de cache (`revalidatePath`/tags, Redis),
  nettoyage de ressources/listeners, cohérence état optimiste ↔ serveur.
