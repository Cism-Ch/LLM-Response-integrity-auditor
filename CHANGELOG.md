# Changelog

All notable changes to **Response Integrity Auditor** are documented in this file.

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
