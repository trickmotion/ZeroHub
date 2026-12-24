# Privacidade e segurança

## Identidade e sessões

O cadastro gratuito ZeroHub é independente das contas dos jogos e serviços integrados. O sistema de identidade usa um serviço de autenticação. No Perfil, é possível consultar dispositivos, encerrar sessões e copiar os dados de exportação disponíveis em JSON.

As integrações conservam informações de navegação no dispositivo, incluindo cookies, cache e sessões. A opção de limpeza local pode remover esses dados e exigir novos logins. Isso não equivale a apagar sua conta ZeroHub.

O cliente usa o armazenamento seguro do Electron para guardar seu token de sessão. Para as atualizações, valida o manifesto assinado e a correspondência do instalador com o arquivo autorizado. Operações sensíveis exibem confirmações no app.

## Discord Rich Presence

O ZeroHub utiliza a conexão IPC local do Discord desktop para exibir a identidade do aplicativo e o tempo de utilização. A atividade não inclui nomes, senhas, cookies ou tokens das contas dos jogos. A visibilidade depende das preferências de atividade do próprio Discord.

## Telemetria e diagnóstico

A documentação anterior do cliente (versão 2.0.0) identificou estes fluxos:

| Fluxo | Informações e condições |
| :--- | :--- |
| Atividade da sessão | Versão e arquitetura do sistema quando uma sessão é restaurada; tentativa periódica de envio (a cada quatro minutos) enquanto autenticada. |
| Relatório remoto de falhas | Somente quando há sessão e a preferência de envio está habilitada (desabilitada por padrão naquela versão). Pode incluir tipo, mensagem, pilha do erro e dados da versão/arquitetura; o cliente limita textos e mascara determinados nomes em caminhos. |
| Diagnóstico no dispositivo | Registra certos eventos técnicos e versões do ambiente local, sem detalhar mensagens ou pilhas nesse fluxo específico. |

Essas informações refletem a análise da versão 2.0.0, não uma auditoria completa da versão atual ou do servidor. A retenção e o tratamento posteriores pelo serviço não foram confirmados. Não compartilhe senhas, cookies, tokens ou relatórios com segredos ao abrir uma issue pública.

[Voltar](../README.md)
