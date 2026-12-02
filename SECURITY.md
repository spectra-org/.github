# Security

## Reporting a vulnerability
Please report privately through GitHub's security advisories: the affected repository's **Security** tab, **Report a vulnerability**. Do not open a public issue for a vulnerability. Fixes go into the next release of the affected repo.

## Scope and state
- Spectra is pre-1.0 and maintained by one person; only the latest release of each repo gets fixes.
- **The vault ([vault](https://github.com/spectra-org/vault): a Bitwarden-compatible client with autofill, an SSH agent and passkeys, and its browser extension) has not been audited.** Its crypto and its handling of secrets are the maintainer's own work, reviewed by no one else so far. Do not rely on it where an audited password manager is required.
- Areas of particular interest: the vault and the browser extension's native-messaging host, the passkey helper (`spectra-fido-helper`, a root service), the shell daemon's socket protocol, and anything that could leak window titles, media metadata or secrets beyond the processes documented in each repo's `AGENTS.md` (Privacy).
