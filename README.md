# SECv1

**INFRASTRUCTURE-AGNOSTIC SECRET MANAGEMENT ENGINE** — an agent-agnostic skill that audits,
classifies, and remediates credential handling in any repository, then wires secret creation into
CI so production secrets are provisioned by automation — never by a human or agent working directly
against production from a development environment.

The governing rule is absolute: **use the `export ENV=$(sed|cat ...)` approach and never expose the
token in chat or commands.** Secret values never appear in chat, logs, prompts, handoffs, memory, or
durable documents.

The skill is a self-contained system prompt in [`SECv1/SKILL.md`](SECv1/SKILL.md). It can be
loaded by any agent that supports system prompts — and ships first-class integration with the
[`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`).

---

## What it does

1. You run **`AUDIT [scope]`**. The skill performs a redacted inventory scan — credential **names**,
   classifications, and locations, never values — and flags misalignment: production credentials
   mixed into development/staging, hardcoded identifiers, committed `.env` files, missing ignore
   rules, and exposure patterns.
2. You send **`INIT`**. Inputs lock and the skill runs autonomously through its stage pipeline
   (`STAGE-100` → `STAGE-700`) to a terminal code:

| Terminal code | Meaning |
|---|---|
| `STAGE-999: SUCCESS_DELIVERY` | Every credential classified and inventoried, local store isolated, redacted templates scaffolded, sync script wired, CI creates production secrets, integrity check green. |
| `BURNOUT-000: ZERO_EXPOSURE_VIOLATION` | A secret value was exposed anywhere (chat, transcript, log, commit, artifact). Work stops; affected credentials must rotate before reuse. |

   Additional commands: **`SYNC [--dry-run|--apply]`** pushes bootstrap/third-party credentials from the
   local `.credentials/` source into the CI secret store (stdin only, names-only dry run by default);
   **`ROTATE <name>`** walks one credential through out-of-band update → re-sync → CI re-provisioning.

---

## Core rules

- **Zero exposure** — never `cat` a credential file to stdout, never `echo "$TOKEN"`, never `set -x`
  around credential blocks, never pass secrets as CLI arguments. Secrets move via
  `printf %s "$VAR" | <cli> secret set ...` only, and variables are `unset` immediately after use.
- **Extraction pattern** — load with `export NAME=$(sed -n ...)` / `export NAME=$(cat ...)` from a
  dedicated, non-committed `.credentials/<project>/<provider>.<txt|json|yaml>` store. Never `source`
  a credential file.
- **Isolation** — `.credentials/` is gitignored, dockerignored, and excluded from CI artifacts;
  files are `chmod 600`, directories `chmod 700`.
- **Classification first** — every credential is classified as internal / third-party / bootstrap,
  dev / staging / prod (`*_PROD` suffix), with an owner, least-privilege scope, and rotation cadence.
  Production credentials must never be reachable from a dev/staging context by accident.
- **Fail fast** — every required variable is asserted non-empty (`[ -n "$VAR" ]`) and liveness-checked
  against its provider endpoint with a timeout (`curl -s -m 20 ...`, status only) before any sync.
- **CI provisions production** — secret creation is wired to CI. GitHub Actions (or GitLab CI / Vault)
  holds the store; deploy jobs write runtime/edge secrets from it. Production secrets are never set up
  directly from a development working environment.
- **No silent fallback** — production deploys fail the build if a `*_PROD` secret is unset; they
  never fall back to staging/default credentials.
- **No hardcoded identity** — account IDs, server identity IDs, IPs, MACs, HMAC identifiers, and
  emails are never hardcoded in CI for secret management; they come from CI variables/bindings.
- **Redacted templates** — `.env.template`, `.env.development.template`, and
  `.env.production.template` scaffold every variable name with redacted placeholders and a
  classification comment. Real values never live in templates.
- **Integrity in the health gate** — a secret-management integrity check runs in CI on every change:
  ignore coverage, template parity, no hardcoded secrets/identifiers, no exposure patterns,
  explicit `*_PROD` mapping. Breach = red build.

---

## Architecture diagram

```text
 .credentials/<project>/ (gitignored, 600/700, raw values HERE only)
        │
        ▼  export NAME=$(sed|cat ...)  ── unset immediately after
 ┌──────────────────────────────────────────────────────────────┐
 │ SYNC (idempotent, stdin-only, --dry-run default)             │
 │  pre-flight: non-empty? ─▶ provider liveness (timeout)       │
 └──────────────────────────────────────────────────────────────┘
        │  printf %s "$NAME" | cli secret set …
        ▼
 CI SECRET STORE ──▶ deploy job provisions RUNTIME secrets (prod:
                     *_PROD explicit, fail-fast, no fallback)
 AUDIT: redacted inventory (names only) ─▶ classify ─▶ templates
```

---

## Requirements

- Any agent capable of loading a system prompt (or the `skills` CLI).
- A target repository you own, with its CI system (GitHub Actions, GitLab CI, or equivalent)
  authenticated for secret-store writes (`gh` with `repo`/`workflow` scopes for GitHub).
- Local bootstrap credentials placed **by hand, out of band**, under `.credentials/<project>/` —
  the skill never asks you to paste a secret into chat.

---

## Installation

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/SECv1
```

### Add to a project or agent

```bash
# Project-level
npx skills add agentic-framework-skills/SECv1
# Global / across agents
npx skills add agentic-framework-skills/SECv1 -g --all
```

### Or load directly

Drop the contents of [`SECv1/SKILL.md`](SECv1/SKILL.md) as the system prompt for your agent.

---

## Usage

```
AUDIT [inventory|classification|ci|exposure]   # redacted scan; emits AUDIT-REPORT.md
INIT                                           # remediate + wire CI autonomously
SYNC [--dry-run|--apply]                       # .credentials/ -> CI secret store (stdin)
ROTATE <name>                                  # one-credential rotation walkthrough
```

Example:

```
AUDIT
INIT
```

After `INIT`, the skill emits each stage in order (`STAGE-100`, `STAGE-200`, …, `STAGE-700`)
and terminates with either `STAGE-999: SUCCESS_DELIVERY` or
`BURNOUT-000: ZERO_EXPOSURE_VIOLATION`.

---

## Stages produced after `INIT`

| Stage | Output |
|---|---|
| `STAGE-100` | Redacted inventory: every credential name, source location, discrepancy, and exposure pattern — never values. |
| `STAGE-200` | Four-axis classification table (origin × environment × owner × lifetime). |
| `STAGE-300` | Isolated `.credentials/` store, ignore rules, permissions, and the three redacted env templates. |
| `STAGE-400` | Idempotent sync script using `export NAME=$(sed|cat ...)` extraction and stdin-only writes. |
| `STAGE-500` | Pre-flight asserts and per-provider liveness checks with timeouts. |
| `STAGE-600` | CI wiring: integrity job in the health gate, production provisioning by CI, `*_PROD` enforcement. |
| `STAGE-700` | Rotation cadence, one-command rotation, and a green CI verification run. |

---

## Repository layout

```text
SECv1/               # skill folder
  SKILL.md           # the system prompt (do not edit unless evolving the skill)
README.md            # this file (you are here)
LICENSE              # MIT
.gitignore           # repository ignore rules
```

> Generated remediation (sync scripts, integrity checks, CI workflows) is written **into your target
> repository** at `INIT` time — never stored here.

### Contributing

Develop in a topic branch from the default branch: `git checkout -b feature/<topic> main` (or
`fix/<topic>`, `bugfix/<topic>`), then open a pull request into `main`. After review, merge and
tag on `main`:
`git tag -a vMAJOR.MINOR.PATCH -m "…" && git push origin vMAJOR.MINOR.PATCH`. Prefer plain
`git pull` — **no rebasing**.

---

## References

- SPECv1 (RFC 2119 vocabulary): <https://github.com/agentic-framework-skills/SPECv1>
- AESEv2 (stage pipeline methodology): <https://github.com/agentic-framework-skills/AESEv2>
- GitHub Actions secrets documentation: <https://docs.github.com/en/actions/security-guides>
- Cloudflare Workers secrets: <https://developers.cloudflare.com/workers/configuration/secrets/>

---

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

The **SECv1 skill itself is MIT-licensed**. Generated remediation artifacts belong to your target
repository and inherit its license.
