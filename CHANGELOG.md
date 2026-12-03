# Changelog

## 1.0.30 — local release candidate (not published)

- Fixed the remaining regression suite failures: 281 tests now pass.
- Public update packages are built from PyInstaller output and reject Python
  source, scripts, and user data.
- Added Ed25519 manifest authentication in addition to SHA-256.
- Hardened GitHub release URL handling and artifact-name validation.
- Added standalone installer target-directory handling, health checks, rollback,
  and automatic restart.
- Update requests no longer save pending UI edits before replacing application
  files.
- Added PT-BR/EN-US locale catalogs, Windows-language detection, persistent
  language selection, and live UI switching.
- Extended parser fixtures and patterns for Portuguese and English Mudae forms.
- Pinned the runtime Discord dependency to `discord.py-self==2.1.0`.
- Made the Give recipient configurable so personal recipient identifiers are
  not embedded in the public application.
- Completed PT-BR/EN-US runtime UI feedback and diagnostic translations.
- Migrated legacy credential fields to Windows DPAPI before backups, applied an
  explicit configuration allowlist, and preserved potentially compromised old
  backups for manual review.
- Replaced the local API's constant header with a per-session bearer token,
  guarded every endpoint, and reduced state-path exposure.
- Required signed-manifest verification for manually selected updates, added a
  signed package-file allowlist and content inspection, and preserved
  standalone rollback material after failure.
- Added numeric Give recipient validation and Portuguese/English page-count
  parsing regression coverage.
- Qualified the Inno Setup 6.7.3 installer locally and audited the frozen
  dependency tree with pip-audit.

This version is staged locally for qualification only. The latest public
release remains 1.0.29 until explicit publication approval.

## 1.0.29

- Published baseline used for this audit.
- Existing public release was not rewritten by this preparation work.

## Evidence

The unreleased changes are local. No GitHub release was published by this
preparation run.
