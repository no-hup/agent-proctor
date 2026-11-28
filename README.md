# agent-proctor (`proctor`)

Catch silent test deletions, weakened assertions, and loosened CI in pull requests.  
Deterministic AST diff receipts. 100% offline. Zero LLM cost. Zero network egress.

[![CI](https://github.com/no-hup/agent-proctor/actions/workflows/ci.yml/badge.svg)](https://github.com/no-hup/agent-proctor/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/no-hup/agent-proctor)](https://github.com/no-hup/agent-proctor/releases/latest)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

![proctor scan terminal demo](assets/demo.svg)

## Install

One-line installer for macOS and Linux (installs precompiled binary to `/usr/local/bin` or `~/.local/bin` with SHA-256 verification):

```bash
curl -fsSL https://raw.githubusercontent.com/no-hup/agent-proctor/main/install.sh | sh
```

<details>
<summary>Other install methods (cargo, binstall, source)</summary>

**Via cargo-binstall:**
```bash
cargo binstall agent-proctor
```

**From source with Cargo:**
```bash
cargo install --git https://github.com/no-hup/agent-proctor agent-proctor --bin proctor --locked
```
</details>

## Why

When an autonomous AI agent (or a human contributor in a rush) opens a pull request and CI turns green, reviewing the diff is deceptively tricky:

- Did CI turn green because the bug was fixed, or because someone added `|| true` to the workflow?
- Did tests pass because the feature works, or because `assert total == 199` was softened to `assert total > 0`?
- Were failing edge cases quietly dropped from a `@pytest.mark.parametrize` table?

Traditional tools fail here:
- **Code coverage** measures lines executed, not assertion quality (`assert total > 0` still gives 100% coverage).
- **LLM PR reviewers** are slow (10–60s), non-deterministic, cost money per token, and upload your proprietary code to third parties.
- **Mutation testing** is thorough, but takes minutes or hours per run.

**`agent-proctor` solves this deterministically in <50ms.**  
Using Tree-sitter AST parsing in Rust, it analyzes git diffs between your base branch and the PR, extracts test and assertion changes, and generates an objective **Test-Change Receipt**.

| Approach | Latency | Network / Egress | Cost | What it catches vs. misses |
|---|---|---|---|---|
| **Coverage tools** | Instant | None | Free | Measures line execution, not assertion strength |
| **LLM PR reviewers** | 10–60s | Sends code offsite | $ / token | Hallucinates, misses subtle test edits in large diffs |
| **Mutation testing** | Minutes–hours | None | Free | Thorough, but far too slow for PR gates or local agent loops |
| **`agent-proctor`** | **<50ms** | **Zero egress (offline)** | **Free** | Precise AST diff receipts: catches deletions, weakening, and CI bypasses |

**What it is not:** `proctor` is not a replacement for code review, nor does it pass judgment on whether your business logic is correct. It is a focused integrity gate: it ensures nobody silently cheats the test suite to make CI turn green.

## Quickstart

### 1. In GitHub Actions (Observe Mode — Zero Disruption)

Add `agent-proctor` to your repository workflow. By default, it runs in **Observe Mode** (`enforce: false`): it posts a clear Markdown receipt to your PR's **GitHub Step Summary** and exits `0` without blocking your pipeline.

```yaml
- uses: no-hup/proctor-action@v1
  with:
    base-ref: ${{ github.event.pull_request.base.sha }}
    head-ref: ${{ github.event.pull_request.head.sha }}
    enforce: false # Set to true when you are ready to block test deletions
```

### 2. Locally via CLI

Run static diff analysis against your default branch (supports Python `pytest`, JavaScript/TypeScript `Jest`, `Vitest`, `node:test`, and Go table tests):

```bash
proctor scan --base main
```

To output the Markdown receipt directly:

```bash
proctor scan --base main --format markdown
```

Example receipt:

```markdown
### 🛡️ Test-Change Receipt (agent-proctor)
- **Added tests:** 2 (all contain exact-value assertions)
- **Modified assertions:** 1 (`assert mod(5, 3) == 1` → `assert mod(5, 3) == 2`)
- **Deleted tests:** 0 | **Internal mocks:** 0 | **CI/config loosenings:** 0
- **Verdict:** 🟢 PASS — test integrity preserved.
```

## What it Catches vs. What it Allows

`agent-proctor` distinguishes between genuine refactors and test suite cheating:

| Category | What it Flags (Blocks in `--strict` or exits 2 on Guard) | What it Allows (Clean Pass) |
|---|---|---|
| **Assertions** | Weakening exact checks (`assert x == 5` → `assert x > 0` or `assert True`), deleting assertions without production symbol deprecation | Legitimate value updates paired with production logic changes (`assert count == 10` → `assert count == 12`) |
| **Test Deletions** | Deleting tests while the tested production function or class is still alive | Deleting obsolete tests when the underlying production function was deleted or renamed |
| **Parametrizations** | Dropping failing rows from `@pytest.mark.parametrize` or Go table tests | Adding new test cases or updating expected outputs |
| **CI & Configs** | Masking failures (`pytest \|\| true`), disabling strict types (`@ts-nocheck`, `/* eslint-disable */`), lowering coverage floors | Benign workflow changes, dependency upgrades, non-test tooling configs |
| **Mocks** | Shadow-mocking internal methods of the exact file being modified | Standard top-level mocking of external APIs, network calls, and databases |

## Dynamic Proof: Did the test actually catch the bug? (`proctor verify`)

Ever wonder if a newly added test actually tests anything, or if it would have passed anyway?

`proctor verify` temporarily checks out the new tests against your **base** branch in an isolated git worktree:

```bash
proctor verify --base main
```

- **Catches Change (`Discriminating`)**: Fails on `base` with an assertion error and passes on `head`. Proven proof that the test catches the bug!
- **Passes on Both (`DoesNotDiscriminate`)**: Passes on both base and head. Completely normal for refactor/characterization tests, but flags that a bugfix PR didn't actually write a failing test first.
- **Broken (`Broken`)**: Fails on head. The test suite itself is broken.

`proctor verify` runs completely offline using your local runners (`pytest`, `jest`, `vitest`, `node:test`). If killed mid-run, it leaves zero dirty files and restores your working tree cleanly.

## Proven on Real Pull Requests

`agent-proctor` was evaluated across hundreds of real-world commits and autonomous agent PRs (Claude Code, Devin, Copilot, SWE-bench):

* **`browser-use`**: Caught silent assertion weakening in `tests/ci/test_telemetry.py` where assertion counts were reduced without production symbol changes.
* **`radiocosmology/caput#360`**: Caught dropped assertions and a deleted test masked behind an advisory `ruff.toml` lint ignore.
* **500-Commit Benchmark Sweep** (`aider`, `SWE-agent`, `browser-use`, `OpenHands`, `litellm`): **0 false positives** on legitimate refactors, bugfixes, and feature additions.

## Agent Loop Integrations

Keep autonomous coding agents honest while they work:

* **Cursor Rule:** Add [`integrations/cursor/proctor.mdc`](integrations/cursor/proctor.mdc) to `.cursor/rules/proctor.mdc`.
* **Claude Code Hook:** Add [`integrations/claude-code/proctor-hook.sh`](integrations/claude-code/proctor-hook.sh) to `.claude/hooks/proctor-hook.sh`.
* **Agent Guidelines:** Append [`integrations/AGENTS.md`](integrations/AGENTS.md) to your repo's `AGENTS.md` or `CLAUDE.md`.

## Security & Privacy Guarantees

* **Zero Network Egress:** Built with zero network/HTTP dependencies (`reqwest`, `hyper`, `curl` are prohibited in `Cargo.lock` and verified in CI). Your code never leaves your runner or laptop.
* **No Telemetry, No Analytics:** Zero tracking, zero phone-home calls.
* **Attested Binaries:** Release binaries include SHA-256 checksums and GitHub artifact attestations (`gh attestation verify`).

## License & Contributing

- Apache-2.0. See [LICENSE](LICENSE).
- Contributions, language parser additions, and issues welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).
