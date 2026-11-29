# Security checks workflow

Reusable workflow `.github/workflows/security.yml`: secret scan, workflow lint and dependency vulnerability checks for pull requests.

## Usage

```yaml
# .github/workflows/security.yml in the calling repository
name: Security

on:
  pull_request:

permissions:
  contents: read

jobs:
  security:
    uses: lablup/.github/.github/workflows/security.yml@<commit SHA>
    permissions:
      contents: read
    # with:
    #   deps: false
```

Pin the workflow to a commit SHA of `lablup/.github`.

## Jobs

A `changes` job runs first. It diffs the PR base and head and decides which jobs run. For events other than pull requests (push, workflow_dispatch) every enabled job runs.

| Job | Runs when | Fails when |
|---|---|---|
| `secrets` | every PR | gitleaks finds a secret in `base..head`. Output is redacted |
| `workflow-lint` | `.github/**` changed | zizmor reports a finding of medium severity or higher |
| `deps` | a lockfile changed | head has a vulnerability (lockfile, package, ID) that base does not (osv-scanner) |
| `go-vuln` | `go.mod` or `go.sum` changed | govulncheck reports a vulnerability, run in each directory with a `go.mod` |
| `rust-advisory` | `Cargo.lock` changed | cargo-audit reports a vulnerability |
| `js-audit` | npm, pnpm or yarn (classic) lockfile changed | audit reports a high or critical advisory. Yarn Berry and Bun lockfiles are skipped with a warning (`deps` covers them) |

Without a base (push, workflow_dispatch), `deps` fails on any vulnerability in the lockfiles.

Auto-detected lockfiles for `deps`: `package-lock.json`, `npm-shrinkwrap.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`, `go.mod`, `Cargo.lock`, `poetry.lock`, `uv.lock`, `Pipfile.lock`, `pdm.lock`, `Gemfile.lock`, `composer.lock`, `requirements.txt`.

## Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `secrets` | boolean | `true` | Run the `secrets` job |
| `workflow-lint` | boolean | `true` | Run the `workflow-lint` job |
| `deps` | boolean | `true` | Run the `deps` job |
| `go-vuln` | boolean | `true` | Run the `go-vuln` job |
| `rust-advisory` | boolean | `false` | Run the `rust-advisory` job |
| `js-audit` | boolean | `false` | Run the `js-audit` job |
| `lockfiles` | string | empty | Newline or comma separated lockfile paths for `deps`. Empty means auto-detect |
| `exclude-paths` | string | empty | Newline or comma separated path prefixes skipped by every job (secret scan allowlist, lockfile and `go.mod` filters) |
| `runs-on` | string | `ubuntu-latest` | Runner label. The jobs expect an Ubuntu x64 runner with `git`, `curl`, `jq` and Node.js (for `js-audit`) |

## Repositories with their own dependency check

Turn the job off:

```yaml
    with:
      deps: false
```

## False positives

- Secrets: add an allowlist to `.gitleaks.toml` at the repository root. For pull requests the file is read from the base branch, so a PR cannot allowlist its own secret. Changes to the file take effect after merge. Use `exclude-paths` for whole directories.
- Workflow lint: configure zizmor in `zizmor.yml` or `.github/zizmor.yml`, or add an inline `# zizmor: ignore[<rule>]` comment. See <https://docs.zizmor.sh/configuration/>.
- Dependencies: osv-scanner reads `osv-scanner.toml` next to the lockfile (`[[IgnoredVulns]]`). govulncheck has no ignore file; use `exclude-paths` for a module.

Protect `.gitleaks.toml`, `zizmor.yml` and `osv-scanner.toml` with CODEOWNERS, because a PR can edit them.

## Tool versions

Every `uses:` action is pinned to a commit SHA. Every downloaded CLI is pinned to a version and a sha256: gitleaks, zizmor, osv-scanner, cargo-audit, pnpm and yarn. govulncheck is the exception: it has no release binaries, so it is installed with `go install` at a pinned version and verified by the Go checksum database. To update a tool, change the version and sha256 together in `security.yml`.
