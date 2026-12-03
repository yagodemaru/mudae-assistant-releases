# Troubleshooting / Solução de problemas

[English](TROUBLESHOOTING.md) · [Português](TROUBLESHOOTING.pt-BR.md)

## Update does not start

- Keep the application open until the update prompt appears.
- Verify that the endpoint is the public repository URL and that the computer
  can reach `github.com` over HTTPS without authentication.
- An unsigned or tampered public manifest is rejected intentionally.
- Check `%TEMP%\MudaeAssistant-install.log` for installer failures.
- Check `%LOCALAPPDATA%\Mudae Assistant\mudae-assistant.log` for application
  diagnostics. Do not send this file publicly without removing personal data.

## Update failed or rolled back

The updater keeps a ZIP under `%LOCALAPPDATA%\Mudae Assistant\_install_backups`
for source-mode installations. A standalone failed health check restores the
previous application files before showing an error; if the update or rollback
fails, the standalone rollback directory is deliberately preserved and its path
is recorded in the installation log. User data is not used as the source of the
new application files.

If a legacy configuration contained a credential, it is moved to Windows
user-protected storage before this backup. Old backups that may already contain
credentials are only flagged and preserved for manual review; do not attach
them to a support request.

If rollback itself fails, do not delete the backup. Close all Mudae Assistant
processes and contact support with the version, Windows version, and the
redacted error message.

## No Mudae messages are detected

Check the monitored channel ID and Mudae bot ID. Interface language does not
change the parser language. The parser currently recognizes the tested
Portuguese and English `$tu`, roll, Kakera, and claim-confirmation forms; an
unknown format is ignored safely. Enable raw Mudae logging only temporarily and
redact names, IDs, and links before sharing diagnostics.
