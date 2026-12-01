# Target Module: Plan, Architecture & Specification Audit

> Loaded on demand from [SKILL.md](../SKILL.md) when the audited artifact is an
> implementation plan, system architecture, or technical specification.

---

## 1. 1-to-1 Traceability Matrix (Anti-Omission & Anti-Scope-Creep)

Check the **top 10–15 most critical requirements/constraints** from the user
prompt or project rules against the proposed plan (prioritized by
irreversibility, security, and data contracts; explicitly note any untracked
secondary scope). Never merge multiple requirements onto one row.

| # | Original Requirement / Constraint | Status | Plan Location | Gap / Note |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `<atomic requirement>` | `Covered` / `Partial` / `Missing` / `Contradicted` | `Step X` | `<factual detail>` |

- **Display rule**: in **Standard** and **Multi-Agent** modes, this matrix acts
  as an internal filter (only gaps appear in the Findings table); in **Debug /
  Pre-mortem** mode, render it explicitly inside `<details>`.
- Any `Missing` or `Contradicted` requirement → at least **`P1`**.
- Any unrequested addition introducing risk, cost, or contract changes (*scope
  creep*) → **`P1`** (or **`P2`** if a product choice is required).

---

## 2. Cross-Step Consistency Audit

Inspect the seams between plan sections:

1. **Data contracts**: do file paths, DB tables/columns, API payloads, types,
   and environment variables referenced in Step A strictly match what Step B
   consumes?
2. **Ordering & dependencies**: does any step assume an artifact (migration,
   `.env` variable, generated type, endpoint) that is only created in a later
   step?
3. **Codebase grounding (`[VERIFIED]` vs `[HYPOTHESIS]`)**: has every existing
   file, hook, middleware, table, or dependency assumed to be "already in place"
   been verified in the repo? Any unverified `[HYPOTHESIS]` on an irreversible
   step is promoted to **`P1`**.

---

## 3. Specification Gap Classification

Classify every unspecified behavior into one of two categories:

| Category | Criteria | Mandatory Action |
| :--- | :--- | :--- |
| **Reversible Default** | Easy to change later without heavy migration or data loss (UI label, internal constant, local helper structure). | Decide consistently with the repo and state it in 1 line. **Does not block execution.** |
| **Blocking Business Decision (`P2`)** | Irreversible or sensitive impact: **security/permissions**, **data model/migration**, **public API contract**, **cost/billing**, **data deletion**, **structural UX**. | **Never decide silently.** Surface under `Blocking Business Decisions (P2)` as a closed question (`Option A` vs `Option B`). |

---

## 4. Lifecycle & Production Readiness Checks

Raise only checks that concretely apply to the context:

- **Existing data & backward compatibility**: what happens to existing DB rows
  or active sessions/clients during and after rollout?
- **Rollback & partial failure**: if Step N fails after Step N-1 succeeds (e.g.,
  DB write succeeds then external API call fails), does state stay consistent?
- **Configuration & secrets**: are new `.env` variables, permissions, webhooks,
  or access rules (RLS, CORS, auth) explicitly accounted for?
- **Objective completion criteria**: does the plan include a deterministic
  verification step (typecheck, test, check scenario) proving completion?
