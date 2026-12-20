<p align="center">
  <img src="assets/banner.png" alt="ZeroHub — Feito para libertar, nunca limitar." width="960">
</p>

# ZeroHub

O **ZeroHub** é um aplicativo desktop para Windows com foco em quem joga **PokeIdle** e acompanha canais na Twitch e na Kick. Ele reúne contas, sessões e ferramentas do jogo em uma janela, com uma visão geral do que está ativo.

O app é gratuito, mantido por contribuições voluntárias. Todos os usuários têm acesso aos mesmos recursos. Este repositório apresenta o produto e será usado para distribuir as versões públicas. O código-fonte é proprietário.

## PokeIdle no ZeroHub

| Recurso | O que você pode fazer |
| --- | --- |
| **Contas e sessões** | Organizar várias contas, acompanhar quais estão conectadas e alternar entre sessões. |
| **Hunt** | Comparar previsões por XP/h, ouro/h, shiny ou fragmentos. Os percentuais usam a previsão da hunt atual como referência. A coroa indica a melhor opção comparável na métrica escolhida. |
| **Auto Captura** | Configurar intervalo de arremesso, prioridade para shiny e regras de uso da melhor pokébola. |
| **Auto Equipar** | Consultar a equipe e o Depot, escolher critérios de PvE ou PvP e decidir se o app sugere ou aplica trocas. É possível manter Pokémon fixos na equipe. |
| **Rotinas diárias** | Configurar Auto Prey e o resgate do Passe de Batalha nas contas selecionadas. |
| **PvP** | Consultar formações, posicionamento, Tier List e passivas. |
| **Mercado** | Configurar regras do Sniper e da reposição automática separadamente, com escopo por conta. |

O seletor de contas indica onde um ajuste de automação será aplicado. As regras do jogo e de cada plataforma integrada continuam valendo.

## Por que o ZeroHub pede cadastro?

A **conta ZeroHub** é usada para entrar no aplicativo e administrar as sessões do próprio ZeroHub. Na tela de entrada, você pode criar uma conta ou entrar com nome de usuário ou e-mail. No Perfil, pode consultar dispositivos e sessões e encerrar o acesso em outros dispositivos.

A conta ZeroHub é separada das contas do **PokeIdle, Twitch e Kick**. Cada integração mantém seu próprio acesso. O cadastro é gratuito.

![Tela de entrada do ZeroHub com acesso à criação de conta](assets/entrada.png)

## Desempenho e memória RAM

O cenário de referência do **ZeroHub 2.0.0** é rodar **quatro contas do PokeIdle e oito streams da Twitch e/ou da Kick ao mesmo tempo**. Oito streams é a carga escolhida para a comparação, não um limite total do aplicativo — o ZeroHub pode operar com mais streams, dependendo do hardware, da qualidade de reprodução e dos modos escolhidos.

- **Consumo médio de RAM:** com **4 contas do PokeIdle em modo Leve** e **streams ativas em modo Ultra leve**, o consumo médio fica na faixa de **1,3 GB a 2,2 GB de RAM** (variando conforme a quantidade de sessões simultâneas e o uso de player de vídeo).
- **Por que é vantajoso usar o ZeroHub:**
  - **Economia de memória em relação ao navegador comum:** em vez de abrir vários perfis e dezenas de abas pesadas no navegador, o ZeroHub aplica **modo Leve** nas contas do jogo, **limite de FPS**, **modo Ultra leve** nas streams e limpeza periódica de cache.
  - **Tudo em uma janela organizada:** reúne contas do PokeIdle, Twitch e Kick com sessões isoladas e um painel de recursos para acompanhar o uso de memória em tempo real.
  - **Menos esforço no dia a dia:** mantém automações, comparações de hunt, resgate de baús e notificações rodando em segundo plano sem poluir o navegador principal.

## Privacidade

- **Conta ZeroHub.** O aplicativo utiliza um serviço de autenticação para cadastro e acesso. O Perfil oferece um comando para copiar em JSON os dados retornados pela exportação da conta.
- **Sessões das plataformas.** O aplicativo mantém dados locais das integrações, como cookies, caches e sessões. A limpeza pode apagar esses dados e exigir um novo login nas plataformas. O aplicativo mostra o alcance da limpeza antes da confirmação.

### Telemetria e diagnósticos na versão 2.0.0

| Tipo | Quando o aplicativo envia ou registra | Dados |
| --- | --- | --- |
| **Sinal de atividade da sessão** | Ao iniciar e restaurar com sucesso uma sessão ZeroHub de uma conta com cadastro concluído. O app tenta enviá-lo novamente a cada quatro minutos enquanto houver token de sessão. | Versão do aplicativo e plataforma com arquitetura, por exemplo `win32-x64`. A requisição é autenticada com a sessão ZeroHub. |
| **Relatório remoto de falha** | Nesse mesmo fluxo de restauração, o app pode tentar enviar um relatório de exceções não capturadas ou rejeições de promessas sem tratamento no processo principal. Requer token de sessão e a preferência local de relatórios habilitada. A preferência é desabilitada por padrão. | Tipo de erro, mensagem, rastreamento de pilha, versão do aplicativo e plataforma com arquitetura. O app reduz o tamanho do texto e mascara determinados nomes de usuário em caminhos locais. A requisição é autenticada com a sessão ZeroHub. |
| **Diagnóstico local** | O app registra o último diagnóstico técnico de certas falhas da interface no dispositivo. Esse registro é separado do relatório remoto. | Tipo de evento, versões do aplicativo, Electron, Chromium e Node.js, plataforma e arquitetura. Esse registro local não inclui mensagem de erro ou rastreamento de pilha. |

Esta descrição cobre os fluxos identificados no cliente desktop 2.0.0. A análise do cliente confirma os dados que ele prepara e as requisições que tenta fazer. Recebimento, retenção e uso posterior pelo serviço ainda não foram verificados.

## Segurança

O ZeroHub usa o armazenamento seguro do Electron para proteger o token de sessão da conta ZeroHub salvo no dispositivo. Alterar senha, encerrar sessões e limpar os dados locais exige confirmação no app. Para atualizar, o cliente verifica a assinatura do manifesto e confere se o instalador corresponde ao arquivo autorizado.

## Próximas versões

O foco é concluir a distribuição do ZeroHub 2.0.0 para Windows e validar a atualização pelo GitHub Releases. As próximas versões devem trazer correções, melhorias de desempenho e refinamentos nas integrações e na interface. Funcionalidades e mudanças confirmadas serão registradas nas notas da versão correspondente.

O instalador ainda está em preparação. Quando o lançamento estiver disponível, os downloads e as notas ficarão em [GitHub Releases](../../releases).
