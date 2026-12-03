# Instalação e configuração

[English](INSTALLATION.md) · [Português](INSTALLATION.pt-BR.md)

## Instalação limpa no Windows

1. Baixe o instalador de uma release aprovada no GitHub.
2. Execute `MudaeAssistant-Setup.exe`. O diretório padrão fica no LocalAppData
   do usuário atual e pode ser alterado.
3. Abra o atalho. A versão standalone não exige Python, pip ou instalação
   separada das dependências do Discord.
4. Escolha o idioma em **Geral**. Na primeira inicialização, Português ou
   Inglês do Windows é detectado; outros idiomas usam Inglês como fallback.
5. Informe IDs dos canais, IDs do Mudae e, opcionalmente, dados da Wishlist. Se
   usar **Give**, configure o destinatário como o `@nome` ou `<@ID>` exibido
   pelo Mudae; o campo começa vazio.
6. Informe o token somente no campo de conexão, clique em **Conectar** e
   pressione **RUN** apenas depois da confirmação.

Os dados pessoais ficam em `%LOCALAPPDATA%\Mudae Assistant`. O diretório de
instalação contém os arquivos do aplicativo e não deve ser usado para editar
configurações pessoais.

## Instalação Python antiga

O launcher em modo fonte é mantido somente por compatibilidade. A migração para
o instalador standalone pode exigir uma execução manual única, pois o novo
pacote público não contém código Python. O atualizador ZIP rejeita a mistura de
formatos fonte/standalone; depois da instalação standalone, as próximas
atualizações assinadas são automáticas. Um artefato escolhido manualmente deve
estar acompanhado do `update_manifest.json` assinado.
