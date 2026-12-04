# Contributing to EEG

Thank you for helping improve AI security tooling. Contributions can include
rules, detector fixes, false-positive reports, fixtures, action integrations,
documentation, and dashboard improvements.

## Before you start

- Search existing issues and pull requests.
- For a large feature or behavior change, open an issue describing the problem
  and proposed approach.
- Do not include credentials, private prompts, production reports, or customer
  data in issues or fixtures.
- Report suspected vulnerabilities privately through
  [SECURITY.md](SECURITY.md).

## Development setup

EEG requires Python 3.10 or newer.

```bash
git clone https://github.com/Breakintelligence/EEG.git
cd EEG
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

Some tests also require the full development environment:

```bash
python -m pip install -r requirements.txt
```

## Validate a change

Run the focused tests for the area you changed. At minimum, package changes
should pass:

```bash
python -m pytest \
  tests/test_cli.py \
  tests/test_sarif.py \
  tests/test_scan_fixtures.py \
  tests/test_catalog_loader.py
```

Smoke-test the CLI with both benchmark fixtures:

```bash
python -m eeg profiles
python -m eeg scan fixtures/vulnerable-agent --profile code --fail-on none
python -m eeg scan fixtures/clean-agent --profile code --fail-on any
```

Changes to the GitHub Action must keep the root
[`action.yml`](action.yml), the README workflow, and the published package
version consistent. Validate YAML and test the action in a fork before opening
a pull request.

## Adding scanner rules or detectors

- Add a focused fixture that demonstrates the unsafe case.
- Add or update a clean fixture that prevents a false-positive regression.
- Keep the severity and remediation text actionable.
- Register the detector through the existing catalog or profile mechanism.
- Avoid claims that require external network access unless the behavior is
  explicitly a cloud or dependency scan.

## Pull requests

1. Create a focused branch from `main`.
2. Make the smallest complete change.
3. Add or update tests and directly related documentation.
4. Run the relevant validation commands.
5. Complete the pull request template, including limitations and security
   impact.

Do not mix unrelated cleanup into a security, detector, or release change.

## Review expectations

Reviewers should verify:

- detection quality on unsafe and clean inputs;
- fail-on and exit-code behavior;
- SARIF and JSON compatibility;
- secrets, path, network, and cloud-credential boundaries;
- backward compatibility for CLI and Action inputs;
- documentation accuracy and reproducible examples.

## Commit and release policy

Use clear, scoped commit messages. Only maintainers publish releases. See
[docs/RELEASING.md](docs/RELEASING.md) for versioning and the `v2` GitHub Action
pointer.
