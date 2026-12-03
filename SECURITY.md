# Security policy

[English](SECURITY.md) · [Português](SECURITY.pt-BR.md)

## Reporting a vulnerability

Do not include Discord tokens, database files, raw Mudae logs, or personal IDs
in a public issue. Send a minimal reproduction and the affected version through
the private contact channel configured by the maintainer.

## Security design

- Public manifests are authenticated with a pinned Ed25519 public key.
- Artifact SHA-256 is checked after download.
- Public binary ZIPs are rejected if they contain `.py`, `.pyw`, PowerShell,
  batch, shell scripts, configuration, database, or signing-key files.
- The Discord token is session-only and is not written to application data,
  backups, logs, or release artifacts.
- Legacy credential fields are migrated to Windows user-scoped DPAPI storage
  before a backup is created; unknown configuration fields are discarded by an
  explicit allowlist. Existing backups that may contain credentials are
  identified and preserved for manual review, never printed or auto-deleted.
- The local API binds to loopback and requires a random per-session bearer token;
  every private endpoint, including state and update checks, is guarded.
- A signed manifest contains an explicit package-file allowlist. ZIP structure,
  paths, symlinks, forbidden names, and text credential markers are inspected
  before installation.
- HTTPS is used for the default GitHub source; certificate validation remains
  delegated to the Windows/Python HTTPS stack.

The application has not undergone an independent penetration test or code-signing
certificate validation. These are remaining launch risks.
