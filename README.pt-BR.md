# Mudae Assistant

Aplicativo desktop para monitorar mensagens do Mudae e executar, de forma
opcional, fluxos de AutoRoll, Wishlist, Kakera, esferas, Give e Marry.

**Documentation:** [English (US)](README.md)

## Distribuição

A versão `1.0.30` é distribuída somente como artefatos standalone assinados do
Windows. As releases antigas baseadas em código-fonte foram removidas do
repositório público de distribuição depois de preservadas em um backup local
privado. Este repositório contém artefatos de distribuição e documentação, não
o código-fonte do aplicativo.

Links de download:

- [Última release](https://github.com/yagodemaru/mudae-assistant-releases/releases/latest)
- [Instalador](https://github.com/yagodemaru/mudae-assistant-releases/releases/latest/download/MudaeAssistant-Setup.exe)

Verifique o manifesto Ed25519 e os valores SHA-256 antes de instalar um
artefato obtido de outra fonte.

## Instalação e primeiro uso

Consulte o [guia de instalação e configuração](docs/INSTALLATION.md). Na
primeira abertura:

1. Escolha o idioma da interface ou aceite a detecção do idioma do Windows.
2. Informe o token necessário apenas para a sessão atual.
3. Configure IDs dos canais, IDs do Mudae, itens da Wishlist e, se necessário,
   o destinatário do Give exibido pelo Mudae.
4. Conecte, confirme o estado e pressione **RUN** deliberadamente.

O token permanece na memória durante a sessão e é limpo do campo após o pedido
de conexão. Ele não é gravado em `config.json` nem no banco de dados.
Se uma instalação legada tiver um token em `config.json`, a inicialização o
migra para o armazenamento DPAPI protegido pelo usuário do Windows antes de
criar um backup; esse armazenamento não entra em backups de configuração ou
instalação.

## Atualizações

O aplicativo consulta o GitHub Releases sem autenticação. Um manifesto assinado
é verificado pela chave pública incorporada ao atualizador e o SHA-256 do
artefato é conferido antes da instalação.

O atualizador aguarda o processo, cria backup local da instalação, preserva os
dados do usuário, executa uma verificação standalone, faz rollback em caso de
falha e reinicia o aplicativo. Um EXE ou ZIP escolhido manualmente só é aceito
ao lado de um manifesto assinado que declare seu SHA-256 e a allowlist do
pacote. Uma instalação Python/em código-fonte antiga pode exigir uma execução
manual única do instalador para migrar para standalone; o atualizador ZIP não
faz essa mudança de formato automaticamente. Consulte o
[guia de solução de problemas](docs/TROUBLESHOOTING.md).

## Privacidade e segurança

- [Política de segurança](SECURITY.pt-BR.md)
- [Política de privacidade](PRIVACY.pt-BR.md)
- [Termos de uso](TERMS_OF_USE.pt-BR.md)

Não há promessa de disponibilidade contínua do Discord, Mudae, Windows ou da
rede. Mensagens desconhecidas ou ambíguas são ignoradas, sem iniciar ações.

## Preparação de releases

O código-fonte é mantido de forma privada. `publicar_github_release.py` exige
uma build local do PyInstaller, uma chave Ed25519 e um comando explícito do
GitHub CLI. Os testes não publicam releases automaticamente.

Consulte o [CHANGELOG](CHANGELOG.md) para alterações verificadas e limitações.
