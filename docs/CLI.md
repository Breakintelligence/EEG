# EEG CLI reference

Package: **`eeg-security`** · entry point: **`eeg`** / **`python -m eeg`**

The CLI is the supported surface for **local use**, **GitHub Actions**, and **PyPI-distributed** scans. Static analysis and dynamic gateway wrapping are both first-class modes.

## Modes

| Mode | Command | Role |
|------|---------|------|
| Static | `eeg --headless [PATH]` or `eeg scan [PATH]` | Catalog SAST profiles over a repo |
| Dynamic | `eeg --gateway-wrap URL` | Local EEG runtime proxy in front of an AI HTTP API |
| Console | `eeg --serve` | Full OSS Django web app |
| Meta | `eeg profiles` | List scan profiles from `catalog.yaml` |

```bash
eeg --help
eeg --headless --help
eeg --gateway-wrap --help
eeg --serve --help
```

## Static scans (`--headless` / `scan`)

```bash
eeg --headless .
eeg --headless ./app --profile full --cloud aws --format sarif -o out.sarif
eeg scan ./app --profile agent --fail-on high --pretty
```

| Option | Values | Default |
|--------|--------|---------|
| `target` | path | `.` |
| `--profile` | `code` `agent` `full` `model` `dep` | `code` |
| `--format` | `json` `sarif` | `json` |
| `--output` / `-o` | file | stdout |
| `--fail-on` | `none` `low` `medium` `high` `critical` `any` | `high` |
| `--cloud` | `aws` `azure` `gcp` `any` | unset |
| `--include-model` | flag | off |
| `--pretty` / `--verbose` | flags | off |

Profiles are defined in `eeg/rules/catalog.yaml` (`scan_profiles`). CI should prefer `--format sarif` for code-scanning upload.

### Exit codes

| Code | Meaning |
|------|---------|
| `0` | No findings at/above `--fail-on` |
| `1` | Findings meet fail threshold |
| `2` | Bad path / usage / hard error |

## Dynamic gateway (`--gateway-wrap`)

Technically: EEG binds a local HTTP server that proxies OpenAI-style chat completions through the EEG gateway runtime (policy, blocks, headers). Upstream URL is normalized to `…/v1/chat/completions` when needed.

```bash
eeg --gateway-wrap https://myaiapp.example --host 127.0.0.1 --port 8787
curl -s http://127.0.0.1:8787/   # health JSON
```

| Option | Default | Notes |
|--------|---------|-------|
| `--gateway-wrap URL` | required | Upstream AI app / API |
| `--host` | `127.0.0.1` | Bind address |
| `--port` | `8787` | Bind port |
| `--no-private-upstream` | off | Reject private/loopback targets |

Local demos against loopback: `EEG_ALLOW_PRIVATE_UPSTREAM=1`.

This is the CLI path for **dynamic** protection where a full in-cluster gateway is not yet deployed. Production orgs typically also use the OSS/SAAS gateway with agent keys (`X-EEG-Agent` / metadata).

## Console (`--serve`)

```bash
pip install eeg-security
eeg --serve --host 127.0.0.1 --port 8000
```

The PyPI package includes the full OSS dashboard (Django + templates/static). Runtime data defaults to `~/.eeg` (override with `EEG_HOME`).

## GitHub Action

The Marketplace Action is the root `action.yml`. Use a released major ref:

```yaml
- uses: Breakintelligence/EEG@v2
  with:
    path: .
    profile: agent
    format: sarif
    output: eeg-results.sarif
    fail-on: high
```

The Action installs `eeg-security` from PyPI (with an optional `version` pin)
and runs:

```bash
python -m eeg scan "$PATH" --profile … --format … --output … --fail-on …
```

Keep Action inputs aligned with these flags when changing the CLI.

Repo CI scans `fixtures/vulnerable-agent` to SARIF, runs focused tests, and
exercises the root Action from `.github/workflows/eeg-scan.yml`.

## PyPI

Workflow: `.github/workflows/publish.yml`

- Trigger: semantic `vX.Y.Z` tag
- Job `validate`: requires the tag and package version to match
- Job `test`: pytest matrix for Python 3.10–3.13
- Job `build-and-publish`: `python -m build` followed by OIDC trusted publishing
- Job `github-release`: creates release notes and moves the `vX` Action major tag

Bump `[project].version` in `pyproject.toml` for each intended release. See
[`RELEASING.md`](RELEASING.md).

## Fixtures

| Path | Purpose |
|------|---------|
| `fixtures/vulnerable-agent` | Must produce multiple critical findings on `code` |
| `fixtures/clean-agent` | Must stay clean on `code` |
| `fixtures/expected/*.json` | Golden expectations for `tests/test_scan_fixtures.py` |

## Packaging notes

- Console script: `eeg = eeg.cli:main` (`pyproject.toml`)
- Package data: rule YAML under `eeg/rules/**`, runtime packs
- Optional extras: `[aws]`, `[azure]`, `[gcp]`, `[all]`, `[dev]`
