# Target Module: Code, Implementation & Bug Fix Audit

> Loaded on demand from [SKILL.md](../SKILL.md) when the audited artifact is
> produced code, a diff, or a bug fix.

---

## 1. Proof Hierarchy & Execution Safety (Tools > Intuition)

Prioritize objective checks in this strict order while separating safe
read-only checks from commands with side effects:

1. **Level 1a — Non-destructive checks (safe in standalone audits)**:
   `tsc --noEmit`, read-only linters, isolated in-memory unit tests.
2. **Level 1b — Side-effect commands (`build`, DB/network integration tests)**:
   in standalone audits, **do not run without user confirmation** if the
   command writes artifacts to disk or touches a DB/external API; reuse
   existing execution logs or fall back to Level 2 and declare it.
3. **Level 2 — Direct codebase inspection (`Grounded`)**: read modified files,
   imports, real types, DB schemas, and direct callers.
4. **Level 3 — Static deduction (`Static only`)**: last resort when no
   tools/files are accessible (caps the verdict at `PASS WITH RESERVATIONS`).

> **Hard rules**: never claim "the code compiles" or "tests pass" without
> executing the command and reading its raw output (in Isolated Reviewer mode
> without own re-execution, forwarded raw output caps proof at `Grounded`, and
> summarized or potentially stale logs remain `[HYPOTHESIS]` → `P1`). Every
> `[VERIFIED]` **expires immediately when a referenced file is edited**
> (re-ground after edits).

---

## 2. Anti-Cosmetic Patch Protocol (Mandatory for All Bug Fixes)

Every bug fix must pass all 3 checks. Any failure = **`P0`** or **`P1`**.

1. **Verified Causal Chain**
   - `Observed symptom` → `Proven root cause ([VERIFIED])` → `Fix mechanism`.
   - *Red flag*: a fix without an identified root cause often relocates the bug.
2. **Blast Radius**
   - Which other files, components, routes, or callers rely on the same
     contract or repeat the exact same buggy pattern?
   - Does the fix break an invariant expected by another caller?
3. **Non-Masking Test**
   - Hunt down **band-aids**: `as any`, `@ts-ignore`, blind `?.` on a value
     that should never be `undefined`, empty `try/catch`, or silent fallbacks
     that let corrupted state propagate downstream.

- **Display rule**: in **Standard** and **Multi-Agent** modes, include a 1-line
  causal chain under `Scope & Proof Level` and list only failures in the
  Findings table; in **Debug / Pre-mortem** mode, detail all 3 checks inside
  `<details>`.

---

## 3. Implementation Blind-Spot Checks

Report only risks **concretely triggerable** in the audited code (each finding
must cite `file:line` + trigger scenario):

- **Atomicity & error paths**: multi-step side effects without transactions,
  rollback, or compensation (e.g., DB updated while upload/job/email fails).
- **Concurrency & idempotency**: double-clicks, webhook/queue retries, or
  parallel requests causing duplicates or race conditions.
- **Data edge cases**: `null`/`undefined`, empty arrays/strings, timezones,
  pagination boundaries, or large volumes.
- **Security & access boundaries**: server-side input validation, auth/authz
  checks (IDOR, RLS), sensitive fields leaked to clients, webhook signature
  verification.
- **Lifecycle & state**: cache invalidation (`revalidatePath`/tags, Redis),
  resource/listener cleanup, optimistic UI ↔ server consistency.
