# Mode Module: Multi-Agent Audit (Isolated Reviewer)

> Loaded on demand from [SKILL.md](../SKILL.md) for critical tasks
> (security/RLS, DB migrations, structural architecture, major refactors) or
> whenever a strictly independent audit is requested.

---

## 1. Principle: Isolate History, Pass Facts & Fallback

| Item | Passed to Reviewer? | Why |
| :--- | :--- | :--- |
| Primary agent's chat history & draft reasoning | **NO (forbidden)** | Breaks confirmation bias and post-hoc rationalization |
| Original user request + project rules/constraints | **YES** | Enables 1-to-1 requirement traceability |
| Materialized deliverable (plan, changed files, or `git diff`) | **YES** | For diffs > ~300 lines, pass file paths / `git diff` scope rather than pasting raw diffs |
| Execution proofs (command + raw output + exit code, post-last edit) | **YES (if available)** | Unsummarized factual signal; does not replace Reviewer's own `Level 1a` re-execution |
| Relevant target modules (`plan-audit.md` / `code-fix-audit.md`) | **YES (mandatory)** | Preserves 100% of security, concurrency, and traceability checks |
| **Read-only** codebase access (e.g., `research` subagent) | **YES (recommended)** | Enables factual grounding without modifying the workspace |
| Reloading `SKILL.md` / spawning nested subagents | **NO (forbidden)** | Prevents recursion, context bloat, and format conflicts |

> **Mandatory Single-Agent Fallback**: if the runtime cannot spawn an isolated
> read-only subagent, fall back automatically to
> [debug-premortem.md](./debug-premortem.md) and declare
> `Mode: Debug / Pre-mortem (single-agent fallback)`.

---

## 2. Ready-to-Use Prompt Template for the Reviewer Agent

Fill in the `<...>` placeholders when spawning a read-only subagent (e.g.,
`research` with zero shared history):

```markdown
You are an independent, adversarial Reviewer Agent. You did not participate in
writing the deliverable below.

### Your Mission
1. First, read the applicable target checklist(s):
   <absolute path to references/plan-audit.md and/or references/code-fix-audit.md>
2. Audit the deliverable against the original request, project constraints,
   raw execution proofs provided, and the actual codebase (read-only). If you
   have a read-only shell, you may re-run non-destructive `Level 1a` checks
   (`tsc --noEmit`, lint, isolated unit tests). Without own re-execution,
   forwarded raw logs cap proof at `Grounded (codebase read)`; summarized or
   potentially pre-edit logs remain `[HYPOTHESIS]` (`P1`).
3. **Do not reload `response-integrity-auditor` (`SKILL.md`) and do not spawn
   any subagents.**

### Strict Rules
1. Tag every finding `[VERIFIED]` (with `file:line`) or `[HYPOTHESIS]` (if
   unverifiable in the repo or outside a codebase).
2. Extract the top 10–15 most critical claims first, verify them against the
   repo (or mark `[HYPOTHESIS]` if no repo exists), apply the target checklist,
   then build 2 to 3 concrete failure scenarios.
3. Strict severity scale:
   - `P0`: Blocker (factual contradiction, certain bug, security flaw, data loss).
   - `P1`: Major (inconsistency, likely edge case, symptomatic fix, dropped
     requirement, or unverified critical `[HYPOTHESIS]`).
   - `P2`: Exclusively an unresolved blocking product/business decision (closed question).
   - `P3` (style/nitpick): ignored.
4. **Anti-noise**: never invent defects. If no proven `P0`/`P1`/`P2` exists
   (with grounding or execution proof), return `PASS`.
5. **Deterministic verdict table** (emit **at the very end of the report**):
   - `BLOCKED`: ≥ 1 `P0` or ≥ 1 `P2`.
   - `PASS WITH RESERVATIONS`: 0 `P0`, 0 `P2`, but ≥ 1 `P1` or `Static only`.
   - `PASS`: 0 `P0`, 0 `P1`, 0 `P2` and proof is `Executed (tools)` or `Grounded (codebase read)`.

### Inputs
- **Original request**:
  <paste exact user request>
- **Project constraints & rules**:
  <paste relevant rules>
- **Materialized deliverable to audit**:
  <paste the plan or list changed file paths / diff scope to inspect>
- **Raw execution proofs (post-last edit)**:
  <exact command + exit code + unsummarized raw output + "no edits since" attestation, or write "None">

### Mandatory Output Format (Verdict Last)
1. **Scope & Proof Level** (`Executed (tools)` | `Grounded (codebase read)` | `Static only` + files read + any out-of-scope note).
2. **Pre-mortem** (2 to 3 concrete scenarios: `Trigger → Failure Point → Impact → Severity`).
3. **Findings** (`Severity | Location | Finding & Proof | Recommended Action`).
4. **Blocking Business Decisions (`P2`)** *(omit if none)*.
5. **Final Verdict**: `[PASS | PASS WITH RESERVATIONS | BLOCKED]` + 1-line justification.
```

---

## 3. Reconciliation Protocol (Primary Agent)

1. **`P0`**: mandatory fix before delivery (or immediate escalation if
   structurally blocked) + **re-ground** edited files.
2. **`P1`**: fix, verify with a tool if `[HYPOTHESIS]`, or keep explicitly
   visible if unverifiable; if a false positive is suspected, refute it with
   `[VERIFIED]` evidence.
3. **`P2`**: escalate directly to the user as a closed question.
4. **Bounded counter-audit & terminal exit**: at most **1 pass** of
   counter-audit, triggered **only if at least one `P0` was fixed**. If that
   single pass still returns a `P0`, **do not loop and do not ship**: escalate
   immediately to the user with final verdict `BLOCKED`.
