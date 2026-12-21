<p align="center">
  <img src="docs/icon.png" width="96" alt="Ícone do AgentHub">
</p>

<h1 align="center">AgentHub</h1>

<p align="center">
  Um agente escreve o código e outro revisa antes de chegar em você.
</p>

<p align="center">
  <a href="https://github.com/vftechbr/agent-hub-releases/releases/latest"><strong>Baixar</strong></a>
  &nbsp;·&nbsp; macOS, Windows e Linux
</p>

<p align="center">
  <img src="docs/prints/kanban-card.png" alt="Card do Kanban na terceira volta, com os motivos das devoluções do Revisor e do QA" width="900">
</p>

Funciona com Claude Code, Codex, opencode, Grok e Antigravity, usando o login que você já tem em cada um.

## Chame outro agente no meio da conversa

<p align="center">
  <img src="docs/prints/grupo.png" alt="Conversa entre Tech Lead, QA e Backend, com um pedido de permissão para rodar os testes" width="900">
</p>

## Desenhe a tela antes de programar

<p align="center">
  <img src="docs/prints/design.png" alt="Três telas de checkout ligadas por setas no canvas, com o chat do agente Design ao lado" width="900">
</p>

## No mesmo app

- Diff, commit e PR
- Rotinas que rodam por horário ou quando abre um PR
- Browser que os agentes usam para testar páginas
- Gasto de tokens por agente e limites do Claude, do Codex e do Antigravity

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
