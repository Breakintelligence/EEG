# Releasing EEG

EEG releases should publish one matching identity across:

- the `vX.Y.Z` Git tag;
- the `eeg-security` PyPI version;
- the GitHub release;
- the `vX` floating major ref used by the GitHub Action.

## Prepare a release

1. Update the `version` in [`pyproject.toml`](../pyproject.toml).
2. Add a dated section to [`CHANGELOG.md`](../CHANGELOG.md).
3. Run the tests and package build described in
   [`CONTRIBUTING.md`](../CONTRIBUTING.md).
4. Merge the release commit into `main`.
5. Create and push a semantic tag matching the package version:

```bash
git tag v2.5.1
git push origin v2.5.1
```

Use the real next version; do not reuse a tag or a PyPI version.

## Automated publication

The release workflow verifies that the tag and `pyproject.toml` version match,
runs the supported Python test matrix, checks the package, publishes to PyPI,
creates the GitHub release, and moves the matching Action major tag (for
example, `v2`).

The PyPI trusted-publisher configuration must target this repository and the
`pypi` GitHub environment. The workflow should be treated as the only normal
publication path.

After publication:

- confirm the PyPI package is installable;
- confirm the GitHub release contains release notes and distributions;
- confirm the Marketplace listing's latest version is the release tag;
- run a temporary workflow with `uses: Breakintelligence/EEG@v2`.

## Marketplace changes

GitHub Marketplace reads the root [`action.yml`](../action.yml). Keep its
`name`, `description`, `inputs`, and `branding` aligned with the README. If the
Action's public interface changes incompatibly, create a new major ref instead
of repointing an existing major unexpectedly.
