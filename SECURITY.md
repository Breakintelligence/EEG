# Security Policy

EEG is a security tool and may scan repositories containing sensitive source,
prompts, configuration, and findings. Treat scan reports as sensitive by
default.

## Reporting a vulnerability

Do **not** open a public issue for a suspected vulnerability in EEG.

Use GitHub's
[private vulnerability reporting](https://github.com/Breakintelligence/EEG/security/advisories/new)
when available. Include:

- the affected release or commit;
- a minimal reproduction;
- the expected and observed behavior;
- the impact and trust boundary affected;
- any known mitigation; and
- whether the issue is already being disclosed elsewhere.

Do not include real credentials, private repositories, customer data, or
production findings. Use synthetic values.

If the private reporting page is unavailable, open a minimal issue without
exploit details and ask a maintainer for a private contact channel.

## Supported versions

Security fixes are prioritized for the latest published release. Pre-release
commits and unsupported historical tags may not receive backports.

## Scope

Examples of in-scope reports include:

- scanner or policy bypasses that contradict documented behavior;
- unsafe handling of reports, paths, credentials, or untrusted repository files;
- action execution or command-injection weaknesses;
- runtime gateway authentication, routing, SSRF, or private-upstream bypasses;
- unsafe dashboard access controls or report exposure;
- dependency or supply-chain flaws in the shipped package.

The following require context before they can be treated as EEG vulnerabilities:

- a detector missing a previously unknown attack technique;
- a false positive in a configurable rule;
- direct network activity that bypasses the EEG gateway and is not documented
  as routed through EEG;
- a weakness limited to a third-party provider, model, or wrapped application.

## Coordinated disclosure

Maintainers will acknowledge complete reports as soon as practical, reproduce
the issue, assess impact, and coordinate publication with the reporter. Please
allow a reasonable fix window and do not publish exploit material before a fix
or documented mitigation is available.

Credit in the release notes or advisory is available on request.
