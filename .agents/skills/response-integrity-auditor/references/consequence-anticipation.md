# Reference: Consequence Anticipation (Pre-Action)

> Loaded on demand from [SKILL.md](../SKILL.md) before an externally visible or
> irreversible action is executed. It complements, and does not replace, the
> artifact audits: those run on what exists, this one runs on what is about to
> happen.

---

## 1. Action Tiers (Set by Worst Plausible Outcome)

| Tier | Examples | Required Treatment |
| :--- | :--- | :--- |
| **T0 — Read-only** | read, search, run tests/typecheck | None; proceed. |
| **T1 — Reversible local** | edit/write files, local commit | 3-line check: what breaks if wrong, how to verify, how to undo. |
| **T2 — External visible** | push, open PR, publish, staging deploy, send message | Compact block (§3). |
| **T3 — Irreversible / wide blast** | destructive migration, data deletion, force-push, prod deploy, secret rotation, payment/real-user send | Compact block (§3) + explicit rollback + user confirmation if `P2`. |

> When in doubt, tier up. The tier follows the worst plausible outcome, never
> the intended one.

---

## 2. Scope & Handoff

- **Before execution only.** If the action is already executed, the artifact
  exists: switch to the normal audit modes.
- **One pass, no loop.** Produce the block, then act or escalate.
- **No re-audit.** Do not repeat the block for the same unchanged action.

---

## 3. Mandatory Pre-Action Block (T2/T3)

Emit these 8 lines **before** acting (compact for T2, shown to the user for T3):

1. **Objective** — the one-line intended outcome.
2. **Blast radius** — files, data, users, money, public contracts, credentials.
3. **Direct effect** — what changes immediately if it succeeds.
4. **Second-order effects** — downstream consumers, caches, retries,
   notifications, billing, observability, CI/automation triggers.
5. **Worst plausible case** — the realistic failure, not a catastrophe fantasy.
6. **Reversibility & rollback** — reversible? exact undo; otherwise say so
   (distinguish technical undo from already-public exposure).
7. **Verification signal** — observable proof to check afterwards (command,
   page, log, status).
8. **Abort criterion** — condition that stops the action before/during execution.

> No invented probabilities and no invented numbers: describe mechanisms and
> observable signals instead.

---

## 4. Grounding & Escalation (SKILL.md Invariants Apply)

- Tag claims `[VERIFIED]` (tool output / file read) or `[HYPOTHESIS]`.
- Unverified critical `[HYPOTHESIS]` on a T3 step → **`P1`**: verify it with a
  tool or surface it explicitly.
- Irreversible trade-off with no obviously correct option → **`P2`**: stop and
  ask a closed question (Option A consequence vs Option B consequence).
- Certain `P0` consequence (data loss, security flaw, production outage) →
  **block the action** until fixed.

---

## 5. Anti-Theater Rules

- `PASS` is valid: if the action is T0/T1 or already protected, say it in one
  line and proceed.
- Cap at **3** failure scenarios; stop when further scenarios are speculative.
- No vague warnings ("be careful"): every consequence names a concrete trigger
  and impact.
- Never weaken a rollback or verification step to make the action pass.
