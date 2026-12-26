# Security

Report a vulnerability privately with
[this repository's form](https://github.com/Get-Sybers/proxmaxxing/security/advisories/new)
(**Security → Report a vulnerability**). Do not open a public issue for a
security problem.

You will get an acknowledgement within 5 working days. Fixes ship as a patch
release with a `CHANGELOG.md` entry under *Security*.

Only the latest minor release line receives security fixes.

## What is in place

- Secret scanning (`gitleaks`) on every commit locally and on every pull request.
- Dependency updates with a 7-day cooldown (Dependabot) and SHA-pinned actions.
