# Solução de problemas

[English](TROUBLESHOOTING.md) · [Português](TROUBLESHOOTING.pt-BR.md)

## A atualização não inicia

- Mantenha o aplicativo aberto até o aviso aparecer.
- Confirme o endereço público do repositório e o acesso HTTPS a `github.com`.
- Manifesto público sem assinatura ou adulterado é rejeitado de propósito.
- Verifique `%TEMP%\MudaeAssistant-install.log`.
- Verifique `%LOCALAPPDATA%\Mudae Assistant\mudae-assistant.log` e remova
  informações pessoais antes de compartilhar qualquer trecho.

## A atualização falhou ou fez rollback

Instalações Python mantêm um ZIP em
`%LOCALAPPDATA%\Mudae Assistant\_install_backups`. Em instalações standalone,
uma falha na verificação restaura os arquivos anteriores antes de exibir o erro;
se a atualização ou o rollback falhar, o diretório de rollback é preservado e
seu caminho é registrado no log de instalação. Os dados pessoais não são usados
como origem dos novos arquivos.

Se uma configuração legada continha uma credencial, ela é migrada para o
armazenamento protegido do usuário antes desse backup. Backups antigos
potencialmente comprometidos são apenas identificados e preservados para
revisão manual; não os envie ao suporte.

Se o rollback também falhar, não apague o backup. Feche todos os processos do
Mudae Assistant e informe as versões e a mensagem de erro sem dados sensíveis.

## Mensagens do Mudae não são detectadas

Confira o ID do canal e o ID do bot Mudae. O idioma da interface não altera o
idioma do parser. Os formatos testados em português e inglês incluem `$tu`,
rolls, Kakera e confirmação de claim; formatos desconhecidos são ignorados com
segurança. Ative o log bruto somente temporariamente e anonimize nomes, IDs e
links antes de compartilhar diagnósticos.
