# Installation and configuration / Instalação e configuração

[English](INSTALLATION.md) · [Português](INSTALLATION.pt-BR.md)

## Clean Windows installation

1. Download the installer from the approved GitHub release.
2. Run `MudaeAssistant-Setup.exe`. The default directory is under the current
   user's LocalAppData and can be changed.
3. Open the shortcut. No Python, pip, or Discord dependency installation is
   required for the standalone build.
4. Select the interface language in **General**. The first launch uses the
   Windows UI language when it is Portuguese or English; all other Windows
   languages fall back to English.
5. Enter channel IDs, Mudae bot IDs, and optional Wishlist data. If you use
   **Give**, configure its recipient as the exact `@name` or `<@ID>` shown by
   Mudae; it is empty by default.
6. Enter the Discord token only in the connection field, click **Connect**, and
   press **RUN** only after the connection is confirmed.

User data lives in `%LOCALAPPDATA%\Mudae Assistant`. The installation directory
contains application files; it must not be used as a place to edit personal
configuration.

## Existing Python-mode installation

The old source-mode launcher is retained only for compatibility. A migration
to the standalone installer may require one manual installer run because the
new public update package intentionally contains no Python source. The ZIP
updater rejects a source/frozen format mismatch; after the standalone build is
installed, subsequent signed updates are automatic. A manually selected
artifact must be accompanied by the signed `update_manifest.json`.
