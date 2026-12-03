# Mudae Assistant 1.0.30

## English

Version 1.0.30 is distributed as a Windows standalone build.

- Update manifests use Ed25519 authentication and SHA-256 artifact hashes.
- The public update ZIP contains only the frozen application and its declared
  package entries; source files, scripts, configuration, databases, and
  credentials are excluded.
- Legacy credential fields are removed from configuration and migrated to
  Windows user-scoped DPAPI storage before backups.
- The local desktop API is loopback-only and uses a per-session bearer token.
- Give accepts a configured numeric Discord ID, mention, or `@name`.
- The interface includes Portuguese (Brazil) and English (US) catalogs.

The installer is not Authenticode-signed. The Ed25519 manifest remains the
distribution integrity control for this release.

## Português (Brasil)

A versão 1.0.30 é distribuída como build standalone para Windows.

- Manifestos de atualização usam autenticação Ed25519 e hashes SHA-256.
- O ZIP público contém somente o aplicativo congelado e as entradas declaradas
  no pacote; código-fonte, scripts, configurações, bancos e credenciais são
  excluídos.
- Campos de credenciais legados são removidos da configuração e migrados para
  armazenamento DPAPI protegido pelo usuário do Windows antes dos backups.
- A API desktop é exclusiva de loopback e usa bearer token por sessão.
- O Give aceita ID numérico Discord, menção ou nome configurado iniciado por
  `@`.
- A interface inclui catálogos Português (Brasil) e English (US).

O instalador não possui assinatura Authenticode. O manifesto Ed25519 é o
controle de integridade da distribuição nesta versão.
