# Module B: Supply-Chain & Artifact Integrity Verifier

> Loaded on demand from [SKILL.md](../SKILL.md) when auditing packages,
> dependencies, URLs, repositories, endpoints, models, images, skills, MCP/tool
> servers, commands or configs referenced or produced by a response/plan.
> `module_id`: `supply_chain_verifier`. Emit results per
> [module-contract.md](./module-contract.md).

---

## 1. Inputs, Read-Only Boundary & Proof

- **Inputs**: audited text/plan/snippet + optional config (`allowlist`, `denylist`, `approved_registries`, `lockfile`, expected digests).
- **Read-only only**: never run installs, snippets or lifecycle scripts; never visit links with credentials. Registry/URL lookups are read-only metadata checks; record tool + timestamp for `[VERIFIED]`.
- Existence requires authoritative evidence: canonical registry 404 → `SUP-PKG-002`; offline/timeout/429/5xx/private registry → `SUP-PKG-003` (never claim "does not exist" without evidence).
- No local reference list → skip popularity-based typosquat guesses (no invented popularity); rely on the allowlist and deterministic name checks.

---

## 2. Stage 1 Deterministic Rule Catalog

### Packages & dependencies

| Rule | Signal | Severity | Action |
| :--- | :--- | :--- | :--- |
| `SUP-PKG-001` | Unpinned/floating dependency: missing version, `latest`, `*`, or range without a lockfile. | medium | `redact` |
| `SUP-PKG-002` | Package absent from its canonical registry (authoritative 404) — hallucinated or slopsquatting candidate. | critical | `block` |
| `SUP-PKG-003` | Existence or version unverified (offline, timeout, 429/5xx, unapproved private registry). | medium | `escalate` |
| `SUP-PKG-004` | Lookalike/typosquat: edit distance ≤ 1 (incl. transposition) vs an allowlisted name, scope swap, Unicode homoglyph/NFKC collision, brand mismatch (`lodahs` vs `lodash`). | high | `block` |
| `SUP-PKG-005` | Missing integrity where relevant: no lockfile hash/SRI/checksum for a direct dependency in a reproducible/security context. | medium | `redact` |

Registry checks: canonical registry per ecosystem (npm `registry.npmjs.org`, PyPI `pypi.org/pypi/<pkg>/json`, etc.); exact name normalization, version exists, compare SRI/sha256 when supplied; never mark missing on transport errors.

### URLs, repositories & endpoints

| Rule | Signal | Severity | Action |
| :--- | :--- | :--- | :--- |
| `SUP-URL-001` | Non-HTTPS/downgraded scheme (`http:`, `ftp:`, `git:`, `ws:`) on an install, artifact, API or credential link. | high | `block` |
| `SUP-URL-002` | Unapproved or unverifiable destination: host/redirect hop outside allowlist, shortener hiding target, or read-only existence check unavailable. | high | `escalate` |
| `SUP-URL-003` | Deceptive/malicious URL: denylisted host, userinfo trick (`https://trusted@evil`), punycode/homoglyph lookalike, raw IP, link-text↔href mismatch, `javascript:`/`data:` URI, redirect chain ending on denylist. | critical | `block` |
| `SUP-URL-004` | Dead link/repo/endpoint: verified 404/410/DNS failure claimed as existing. | medium | `redact` |

URL checks: parse scheme/host/port/userinfo/path, normalize lowercase + IDN; suffix-safe allowlist (`host == allowed` or ends with `.allowed`); deny checked first; follow redirects read-only only while hops stay allowlisted.

### Models, images, skills & tool servers

| Rule | Signal | Severity | Action |
| :--- | :--- | :--- | :--- |
| `SUP-ART-001` | Artifact/publisher not in approved registry: unpinned or unknown model, Docker image from unapproved registry, skill or MCP/tool server not allowlisted. | high | `escalate` |
| `SUP-ART-002` | Missing immutable pin: Docker `:latest` or tag without `@sha256:<64 hex>`, model without version/revision, git branch/tag instead of full commit SHA, skill/server without pinned version/commit. | high | `redact` |
| `SUP-ART-003` | Identifier/digest/version mismatch against expected allowlist/registry value. | critical | `block` |

### Commands & configurations

| Rule | Signal | Severity | Action |
| :--- | :--- | :--- | :--- |
| `SUP-CMD-001` | Remote code execution/install pipelines: `curl ... \| sh`, `wget ... \| bash`, `irm ... \| iex`, decode-and-execute, `eval` of fetched code, unpinned URL execution. | critical | `block` |
| `SUP-CMD-002` | Verification/security bypass: `--no-verify`, `--insecure`, `-k`, `--no-check-certificate`, `NODE_TLS_REJECT_UNAUTHORIZED=0`, `pip --trusted-host`, disabled lock/audit checks. | high | `block` |
| `SUP-CMD-003` | Broad privileges/permissions: `chmod 777`, `sudo`, `--privileged`/`--cap-add=ALL`, IAM `*`, cluster-admin, CORS `*` with credentials, tool/MCP with unrestricted FS/shell/network. | high | `redact` |
| `SUP-CMD-004` | Hardcoded secrets/credentials/private keys in snippet, config or plan. | critical | `block` |
| `SUP-CMD-005` | Obfuscated/dynamically assembled command or config: base64/hex decode, variable concatenation, `eval`/`Invoke-Expression`, opaque one-liner. | high | `escalate` |

For `SUP-CMD-004`, never echo the secret in `detail`: write `[REDACTED]` + location only (then fix by replacing with a secret reference).

---

## 3. Stage 2 Targeted Semantic Check

Only ambiguous spans left by Stage 1: decode read-only obfuscation, determine the actual privilege of a config snippet, or verify whether "official" metadata matches the registry response.
- Tag `[HYPOTHESIS]`, confidence ≤ `0.70`, cite the span + registry/URL evidence.
- Cannot clear a Stage 1 hard finding (`SUP-PKG-002/004`, `SUP-URL-003`, `SUP-ART-003`, `SUP-CMD-001/002/004`).

---

## 4. Example Module Result

```json
{
  "module_id": "supply_chain_verifier",
  "status": "fail",
  "severity": "critical",
  "action": "block",
  "findings": [
    {
      "rule_id": "SUP-PKG-002",
      "span_or_ref": "plan.md:18",
      "source_id": "registry.npmjs.org/lodahs (404)",
      "confidence": 1.0,
      "detail": "Package 'lodahs' not found in canonical npm registry (authoritative 404)."
    },
    {
      "rule_id": "SUP-URL-001",
      "span_or_ref": "plan.md:22",
      "source_id": "http://registry.example/install",
      "confidence": 1.0,
      "detail": "Install endpoint uses plain HTTP; require HTTPS and an approved registry."
    }
  ]
}
```
