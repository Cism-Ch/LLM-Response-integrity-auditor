# Changelog

All notable changes to **Response Integrity Auditor** are documented in this file.

## [2.1.0] - 2026-12-16

### Added
- **Pre-Action Consequence Anticipation mode (`references/consequence-anticipation.md`)**: runs before an externally visible or irreversible action is executed (push, release, destructive migration, data deletion, deploy, send/payment), graded across action tiers `T0` (read-only) to `T3` (irreversible / wide blast).
- **Mandatory 8-line Go/No-Go block (T2/T3)**: objective, blast radius, direct effect, second-order effects (including CI/automation), worst plausible case, reversibility & rollback (distinguishing technical undo from already-public exposure), verification signal, and abort criterion.
- **Escalation & anti-theater rules**: reuses `[VERIFIED]`/`[HYPOTHESIS]`, `P0`/`P1`/`P2` (unverified critical hypothesis on T3 → `P1`; irreversible trade-off → `P2` closed question; certain `P0` blocks the action), with valid `PASS`, max 3 failure scenarios, no invented probabilities, and no rollback weakening.

### Changed
- `SKILL.md` description now also activates before externally visible or irreversible actions, in addition to artifact audits.
- `SKILL.md` routing adds a **Pre-Action** section (§2.0) ahead of audit modes; §3 materialized-artifact rule and §4 verdict table are explicitly scoped, with the Go/No-Go block replacing the canonical audit report for Pre-Action mode.
- `README.md` updated for v2.1.0: module tree, routing diagram, execution modes table, usage example, and Pre-Action output preview.

## [2.0.0] - 2026-12-01

### Added
- Deterministic verdict table (`BLOCKED` / `PASS WITH RESERVATIONS` / `PASS`) shared across `SKILL.md` and `references/reviewer-subagent.md`.
- Anti-anchoring output order: `Final Verdict` is now strictly emitted at the end of the report, evaluated on **residual** findings.
- Strict mode exclusivity & priority rule (`explicit` > `Multi-Agent` > `Debug / Pre-mortem` > `Standard`).
- Single-agent fallback (`Debug / Pre-mortem`) when isolated read-only subagents are unavailable.
- Mandatory injection of target checklists (`plan-audit.md` / `code-fix-audit.md`) into the Isolated Reviewer prompt, plus raw post-edit execution proof rules and bounded 1-pass counter-audit with terminal escalation.
- Anti-stale grounding rule (`[VERIFIED]` expires immediately on file edit) and Level 1a (non-destructive) vs Level 1b (side-effect) execution safety separation.
- Empirical dogfooding case study (`examples/dogfooding-self-audit.md`), `LICENSE` (MIT), `.gitignore`, and `.gitattributes`.

### Changed
- Migrated canonical workspace path from `.agent/skills/` to `.agents/skills/`.
- Promoted unverified critical `[HYPOTHESIS]` items to `P1` (never hidden); reserved `P2` exclusively for blocking business decisions.
- Replaced the non-existent `/audit-debug` slash command with `/response-integrity-auditor` + `debug` / `pre-mortem` keywords.
- Added negative trigger exclusions in `SKILL.md` frontmatter and capped Pass 1 extraction at the top 10–15 critical claims.
- Translated all skill files and documentation into English.

## [1.0.0] - 2026-12-01

### Added
- Initial modular Progressive Disclosure architecture (`SKILL.md` + 4 specialized reference modules).
- Core anti-bias invariants (`[VERIFIED]` vs `[HYPOTHESIS]`, anti-cosmetic patch protocol, reversible defaults vs blocking decisions, right to `PASS`).
