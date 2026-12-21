<p align="center">
  <img src="docs/icon.png" width="96" alt="Ícone do AgentHub">
</p>

<h1 align="center">AgentHub</h1>

<p align="center">
  Claude Code, Codex, opencode, Grok e Antigravity na mesma conversa, no mesmo projeto.
</p>

<p align="center">
  <a href="https://github.com/vftechbr/agent-hub-releases/releases/latest"><strong>Baixar</strong></a>
  &nbsp;·&nbsp; macOS, Windows e Linux
</p>

<p align="center">
  <img src="docs/prints/grupo.png" alt="Conversa em que o Tech Lead chamou o QA e o Backend; o Backend pede permissão para rodar os testes" width="900">
</p>

Aqui o Tech Lead recebeu o pedido e chamou o QA e o Backend. O Backend mudou o código e quer rodar os testes; o comando
só roda se você permitir. Cada um pode usar uma CLI diferente.

O AgentHub não vende modelo nem pede chave de API. Ele abre as CLIs instaladas no seu computador, com o seu login.

## Kanban

<p align="center">
  <img src="docs/prints/kanban.png" alt="Quadro com as raias Fazer, Revisão, Testes, Sua aprovação e Feito; três agentes trabalhando e um card esperando aprovação" width="900">
</p>

Cada raia tem um agente. Por padrão, cada card roda numa worktree separada do git. Quando a revisão ou os testes
reprovam, o card volta para quem fez, com o motivo:

<p align="center">
  <img src="docs/prints/kanban-card.png" alt="Card na terceira volta: o Revisor devolveu por causa da faixa de CEP, o QA por causa do recibo, e o Backend está corrigindo" width="900">
</p>

Este está na terceira volta. O Revisor achou um CEP da Bahia na faixa do Sudeste, e o QA viu que o recibo ainda cobrava
frete.

## Diff, commit e PR

<p align="center">
  <img src="docs/prints/mudancas.png" alt="Diff de src/checkout/frete.ts com a regra de frete grátis" width="900">
</p>

## Design

<p align="center">
  <img src="docs/prints/design.png" alt="Canvas com três telas de checkout, Carrinho, Entrega e Pix, ligadas por setas, e o chat com o agente Design ao lado" width="900">
</p>

As telas são HTML e CSS. O agente desenha, você arrasta os blocos e edita. As setas viram um protótipo clicável.

## Rotinas

<p align="center">
  <img src="docs/prints/rotina.png" alt="Rotina Revisão de PR, com um caminho para PR aprovado e outro para PR reprovado" width="900">
</p>

Esta roda a cada PR: o Revisor lê, deixa um rascunho de comentário e, se aprovou, a rotina pergunta se pode fazer o
merge. Também dá para disparar por horário, falha de CI no GitHub, comando ou webhook.

## Também tem

- Browser por projeto, que os agentes usam para testar páginas
- Gasto de tokens por agente, time e modelo, com orçamento mensal
- Limites do Claude, do Codex e do Antigravity sempre à vista
- Conectores para GitHub, Jira, Linear, Sentry e outros, com as credenciais no keychain do sistema
- Agentes e skills prontos para instalar

## Instalar

1. Baixe o instalador em [Releases](https://github.com/vftechbr/agent-hub-releases/releases/latest):

   | Sistema               | Arquivo                                                                          |
   |-----------------------|----------------------------------------------------------------------------------|
   | macOS (Apple Silicon) | `AgentHub-<versão>-mac-arm64.dmg`                                                |
   | macOS (Intel)         | `AgentHub-<versão>-mac-x64.dmg`                                                  |
   | Windows               | `AgentHub-<versão>-win-x64.exe`                                                  |
   | Linux                 | `AgentHub-<versão>-linux-x86_64.AppImage` ou `AgentHub-<versão>-linux-amd64.deb` |

2. Instale e faça login em pelo menos uma CLI:
   [Claude Code](https://docs.claude.com/en/docs/claude-code/setup), [Codex](https://github.com/openai/codex),
   [opencode](https://opencode.ai/docs/) 2.x, [Grok](https://docs.x.ai/build/overview) ou
   [Antigravity](https://antigravity.google/download).
3. Abra o AgentHub, escolha a pasta do projeto e crie o primeiro agente.

No macOS, o app é assinado e notarizado pela Apple. No Windows, o instalador ainda não é assinado: se o SmartScreen
avisar, clique em **Mais informações** e depois em **Executar assim mesmo**.

O app avisa quando sai versão nova. O que mudou em cada uma está nas
[Releases](https://github.com/vftechbr/agent-hub-releases/releases).
