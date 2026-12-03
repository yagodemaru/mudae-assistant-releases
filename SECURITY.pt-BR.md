# Política de segurança

[English](SECURITY.md) · [Português](SECURITY.pt-BR.md)

## Relato de vulnerabilidade

Não inclua tokens do Discord, bancos de dados, logs brutos do Mudae ou IDs
pessoais em uma issue pública. Envie uma reprodução mínima e a versão afetada
por um canal privado configurado pelo mantenedor.

## Modelo de segurança

- Manifestos públicos são autenticados com uma chave pública Ed25519 fixada.
- O SHA-256 do artefato é conferido depois do download.
- ZIPs binários públicos são rejeitados quando contêm `.py`, `.pyw`, PowerShell,
  scripts batch/shell, configurações, banco de dados ou chaves de assinatura.
- O token do Discord existe somente na sessão e não é gravado em dados do
  aplicativo, backups, logs ou artefatos de release.
- Campos de credencial legados são migrados para o DPAPI protegido pelo usuário
  do Windows antes de criar backups; campos desconhecidos são descartados por
  uma allowlist explícita. Backups antigos potencialmente comprometidos são
  identificados e preservados para revisão manual, sem conteúdo em logs e sem
  exclusão automática.
- A API local usa loopback e exige um bearer token aleatório por sessão; todos
  os endpoints privados, inclusive estado e checagem de atualização, são
  protegidos.
- O manifesto assinado contém uma allowlist explícita de arquivos. Estrutura,
  caminhos, links simbólicos, nomes proibidos e marcadores textuais de
  credenciais são inspecionados antes da instalação.
- A origem GitHub padrão usa HTTPS; a validação do certificado fica a cargo da
  pilha HTTPS do Windows/Python.

O aplicativo não passou por teste independente de penetração nem por validação
de certificado de assinatura de código. Esses riscos continuam pendentes antes
do lançamento.
