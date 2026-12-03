# Mudae Assistant

Desktop automation for monitoring Mudae messages and managing optional
AutoRoll, Wishlist, Kakera, sphere, Give, and Marry workflows.

**Documentation:** [Português (Brasil)](README.pt-BR.md)

## Distribution

Version `1.0.30` is distributed as signed, standalone Windows artifacts only.
The older source-based releases were removed from the public distribution
repository after being preserved in a private local backup. This repository
contains distribution assets and documentation, not application source code.

Download links:

- [Latest release](https://github.com/yagodemaru/mudae-assistant-releases/releases/latest)
- [Latest installer](https://github.com/yagodemaru/mudae-assistant-releases/releases/latest/download/MudaeAssistant-Setup.exe)

Verify the Ed25519 manifest and SHA-256 values before installing an artifact
obtained from another source.

## Requirements

- Windows 10 or Windows 11, x64.
- A Mudae/Discord account and a monitored channel.
- The standalone installer does not require Python or a separate dependency
  installation.

The selfbot mode uses a user account and may be restricted by Discord's rules.
Review [Terms of Use](TERMS_OF_USE.md) before enabling automation.

## Installation and first use

See [Installation and configuration](docs/INSTALLATION.md). On first launch:

1. Choose the interface language, or accept the Windows-language detection.
2. Enter the required Discord token for the current session.
3. Configure channel IDs, Mudae bot IDs, Wishlist entries, and (if needed) the
   Give recipient shown by Mudae.
4. Connect, confirm the state, and press **RUN** deliberately.

The token is held in memory for the session and is cleared from the input after
the connection request. It is not written to `config.json` or the database.
If a legacy installation contains a token in `config.json`, startup migrates it
to Windows user-protected DPAPI storage before creating a backup; the credential
store is not included in configuration or installation backups.

## Updates

The application checks the configured GitHub Releases endpoint without
authentication. A signed manifest is verified against the public key pinned in
the updater, then the artifact SHA-256 is checked before installation.

The updater waits for the current process, creates a local installation backup,
preserves user data, runs a standalone health check, rolls back on failure, and
restarts the application. A manually selected EXE or ZIP is accepted only when
it is next to a signed manifest that declares its SHA-256 and package allowlist.
An old Python/source installation may require one manual installer run to move
to standalone; the format is not migrated automatically by the ZIP updater. See
[Troubleshooting](docs/TROUBLESHOOTING.md).

## Privacy and security

- [Security policy](SECURITY.md)
- [Privacy policy](PRIVACY.md)
- [Terms of Use](TERMS_OF_USE.md)

No claim is made that Discord, Mudae, Windows, or the network is always
available. Unknown or ambiguous Mudae messages are ignored rather than used to
trigger an action.

## Development and release preparation

The application source is maintained privately. `publicar_github_release.py`
requires a local PyInstaller build, an Ed25519 signing key, and an explicit
GitHub CLI command. It does not publish automatically during tests.

See [CHANGELOG](CHANGELOG.md) for verified changes and known limitations.
