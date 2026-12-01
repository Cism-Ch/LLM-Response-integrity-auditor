# Mode Module: Debug / Pre-mortem

> Loaded on demand from [SKILL.md](../SKILL.md) when the user invokes
> `/response-integrity-auditor` with `debug` or `pre-mortem`, on complex
> artifacts (> 5 files or dense architecture), or as a single-agent fallback.

---

## 1. Prerequisite & Anti-Anchoring Execution Order

1. **Materialized artifact required**: this mode only runs against an existing
   deliverable (written plan, files on disk, or `git diff`). If no deliverable
   exists yet, write/materialize it first and then run this audit (never audit
   a "phantom draft").
2. **Strict emission order**: explicitly generate **Passes 1 and 2** (plus the
   target module checklists) **BEFORE** Pass 3 and **BEFORE** the **Final
   Verdict** placed at the very end of the response.
3. **Ergonomics**: wrap Passes 1 & 2 in a collapsible `<details>` block at the
   top of the response to keep the summary clean while allocating explicit
   audit tokens before the verdict.

```markdown
<details>
<summary>Audit Debug — Passes 1 & 2 (Claims, Checklists & Pre-mortem)</summary>

... Pass 1 (top 10–15 claims) ...
... Target checklists (1-to-1 matrix and/or 3 bug-fix checks) ...
... Pass 2 (2 to 3 concrete Pre-mortem scenarios) ...

</details>

<!-- Pass 3: Canonical report with Final Verdict as the last section -->
```

---

## 2. Explicit Pass 1: Capped Atomic Claim Extraction

Extract the **top 10–15 most critical claims or commitments** from the
deliverable (prioritized by irreversibility, security, and data contracts)
before making any judgment. If the deliverable exceeds this cap, explicitly
state the secondary scope left out.

| ID | Extracted Critical Claim | Status | Proof (`file:line` / tool) or Gap |
| :--- | :--- | :--- | :--- |
| A1 | `<atomic fact or commitment>` | `[VERIFIED]` / `[HYPOTHESIS]` | `<factual proof or gap>` |
| A2 | `<atomic fact or commitment>` | `[VERIFIED]` / `[HYPOTHESIS]` | `<factual proof or gap>` |

- Include inside `<details>` the **1-to-1 traceability matrix** (if Plan
  target) and/or the **3 anti-cosmetic bug-fix checks** (if Code/Bug Fix target).
- **Pass 1 exit rule**: any `[HYPOTHESIS]` on a structural or irreversible step
  that cannot be immediately verified via tools is promoted to **`P1`** in
  Pass 3 (never hidden).

---

## 3. Explicit Pass 2: Concrete Scenario Pre-mortem

Construct **2 to 3 concrete, sequenced failure scenarios** capable of breaking
the proposal under realistic conditions.

> **No vague platitudes** (e.g., "watch out for security", "handle edge
> cases"). Every scenario must describe a reproducible chain of events.

Mandatory format per scenario:

1. **Scenario S1 — `<short title>`**
   - **Trigger / Initial State**: `<exact input, DB state, concurrency, or config>`
   - **Failure Point**: `<exact location in the materialized artifact>`
   - **Real Impact**: `<user-facing bug, data corruption, vulnerability, outage>`
   - **Realism & Severity**: `P0` / `P1` / `P2 (Business Decision)` *(or `Dismissed` if already protected by `[VERIFIED]`)*

*(On a small, well-covered change, if fewer than 2 realistic scenarios exist,
state that factually rather than inventing artificial failure modes.)*

---

## 4. Transition to Pass 3

- Apply the **Canonical Output Format** from [SKILL.md](../SKILL.md) with the
  **Final Verdict as the last section**, strictly derived from the deterministic
  verdict table on **residual findings**.
- During self-audits on produced work: fix verifiable `P0`/`P1` issues (and
  re-ground edited files), summarize them in 1 line under `Fixed & re-grounded`,
  keep unverifiable critical `[HYPOTHESIS]` (`P1`) explicitly visible, and
  surface `P2` items as closed questions.
