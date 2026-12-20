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

## O que aparece no Início

Depois de entrar, o **Início** mostra um painel com as contas ativas, o estado das sessões, o monitor de CPU e memória e um resumo de Twitch e Kick. Os atalhos do painel levam a contas, lives, extensões e atividades.

![Tela Início com resumo de contas, monitor de recursos e farming](assets/inicio.png)

## Twitch, Kick e aparência

As áreas de **Twitch** e **Kick** reúnem canais, lives em reprodução, metas e histórico de pontos. Em **Aparência**, você pode escolher entre Escuro, AMOLED e Midnight Blue.

| Automações | Aparência |
| --- | --- |
| ![Auto Equipar e o submenu de Automações](assets/automacoes.png) | ![Temas Escuro, AMOLED e Midnight Blue](assets/aparencia.png) |

As capturas foram feitas com um perfil de demonstração.

## Privacidade

- **Conta ZeroHub.** O aplicativo utiliza um serviço de autenticação para cadastro e acesso. O Perfil oferece um comando para copiar os dados retornados pela exportação da conta em JSON.
- **Sessões das plataformas.** O app mantém dados locais das integrações, como cookies, caches e sessões. A limpeza pode apagar esses dados e exigir um novo login nas plataformas. O aplicativo mostra o alcance da limpeza antes da confirmação.
- **Preferências, telemetria e diagnósticos.** São categorias distintas dos dados de login. A documentação de privacidade do lançamento detalhará quais dados ficam no dispositivo, o que é enviado, para qual finalidade e quais controles estão disponíveis. A revisão do serviço ainda está em andamento.

## Segurança

O ZeroHub usa o armazenamento seguro do Electron para proteger o token de sessão da conta ZeroHub salvo no dispositivo. Alterar senha, encerrar sessões e limpar os dados locais exige confirmação no app. Para atualizar, o cliente verifica a assinatura do manifesto e confere se o instalador corresponde ao arquivo autorizado.

## Próximas versões

O foco é concluir a primeira distribuição para Windows e validar a atualização pelo GitHub Releases. As próximas versões devem trazer correções, melhorias de desempenho e refinamentos nas integrações e na interface. Funcionalidades e mudanças confirmadas serão registradas nas notas da versão correspondente.

O instalador ainda está em preparação. Quando o lançamento estiver disponível, os downloads e as notas ficarão em [GitHub Releases](../../releases).
