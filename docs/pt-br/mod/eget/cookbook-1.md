---
url: /pt-br/mod/eget/cookbook-1.md
---
# As ferramentas open source de IA indispensáveis de 2026 — todas instaladas com o x eget

É 2026, e as ferramentas de programação com IA estão em todo lugar. Claude Code, Codex CLI, OpenCode — viraram a ferramenta diária de muita gente. As ferramentas em si são ótimas, mas depois de um tempo de uso alguns pontos de dor começam a aparecer: tokens queimando rápido demais, gerenciar vários agents ao mesmo tempo e nunca ter certeza do que cada agent está fazendo. Vamos ver abaixo as ferramentas que atacam esses pontos específicos:

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```

## rtk: todo desenvolvedor que usa IA deveria instalar

[rtk-ai/rtk](https://github.com/rtk-ai/rtk), 68 mil stars.

```bash
x eget use rtk
```

Pondo de forma simples, é um proxy de CLI — fica entre o seu AI agent e o shell, comprimindo a saída dos comandos antes de repassá-la ao modelo.

Imagine o seguinte: você pede ao Claude Code ajuda para depurar alguma coisa. Ele roda `ls`, `cat`, `grep`, `git diff`, `cargo test`, um depois do outro. A saída de cada comando é enfiada na janela de contexto, e a maior parte é ruído que o modelo não precisa. O rtk filtra e comprime essas saídas de forma inteligente. O número oficial é de 60–90% de economia de tokens.

Pela minha própria experiência, **a economia de tokens é legal, mas o verdadeiro ganho é a resposta mais rápida**. Quando a janela de contexto não fica lotada, o agent responde de forma perceptivelmente mais rápida e tem menos chance de "esquecer" o contexto anterior no meio da conversa. Isso é especialmente perceptível em projetos Rust — os logs de erro do `cargo test` podem passar de centenas de linhas, e o rtk corta tudo isso até o que realmente importa.

É um único binário Rust, com overhead abaixo de 10ms, e traz regras de filtragem para mais de 100 comandos. Isso cobre praticamente toda ferramenta de CLI que você usaria no dia a dia.

## abtop: veja o que seus agents estão fazendo de relance

[graykode/abtop](https://github.com/graykode/abtop), mais de 3.200 stars.

```bash
x eget use abtop
```

Se você já usou btop ou htop, a interface do abtop vai parecer em casa — o mesmo estilo de TUI, só que monitorando as sessões dos seus AI agents em vez dos processos do sistema.

Ele descobre automaticamente as sessões de Claude Code, Codex CLI e OpenCode em execução na sua máquina e mostra o uso de tokens de cada agent, a proporção restante da janela de contexto, o status do rate limit, os processos filhos e as portas ocupadas — tudo em tempo real.

Eu instalei pela primeira vez porque tinha três janelas do Claude Code rodando ao mesmo tempo — uma refatorando o backend, uma construindo o frontend e uma corrigindo a configuração de CI. Alternando entre elas, eu logo perdia de vista qual estava esperando input, qual estava com rate limit e qual já tinha terminado. O abtop junta tudo isso em uma tela só. O status do agent fica claro na hora: trabalhando, esperando input, com rate limit, concluído.

## herdr: tmux para AI agents

[ogulcancelik/herdr](https://github.com/ogulcancelik/herdr), mais de 10 mil stars.

```bash
x eget use ogulcancelik/herdr
```

Se o abtop ajuda você a _ver_ todos os seus agents, o herdr ajuda você a _gerenciá-los_. É um multiplexador de agents baseado em terminal — pense no tmux, mas para agents.

Cada agent roda no seu próprio painel de terminal real (não em um pseudo-terminal emulado, então até TUIs de tela cheia renderizam corretamente), com uma barra lateral que marca o status de cada agent: 🔴 bloqueado / 🟡 trabalhando / 🔵 concluído / 🟢 ocioso. Você divide painéis, usa abas e workspaces e arrasta com o mouse — exatamente como no tmux.

O que me convenceu no herdr foi a **persistência de sessão**. Feche o terminal, desligue o notebook — os agents não morrem. Um servidor em segundo plano continua rodando, e você pode reconectar de outro terminal (ou até via SSH do celular) e retomar de onde parou, com todo o estado dos agents intacto. Para tarefas longas como refatorações de grande porte, você não precisa viver com o medo da conexão do terminal cair.

Diferente de muitas ferramentas de gerenciamento de agents, o herdr não é um app de GUI. É um único binário Rust (cerca de 10MB), sem casca Electron, sem restrição de SO, sem cadastro de conta, sem telemetria. Ele roda no seu terminal e é tão natural quanto usar tmux.

## x eget: instalando ferramentas open source de IA

Você provavelmente reparou em uma coisa: as três ferramentas compartilham exatamente o mesmo padrão de comando de instalação — `x eget use` seguido do nome do repo.

O [x eget](https://x-cmd.com) faz uma coisa simples: pega o binário pré-compilado pelo autor direto da página oficial de Release do GitHub / GitLab / Codeberg, extrai e coloca em `~/.local/bin`. Ele resolve um problema real: **muitas ferramentas novas que crescem rápido ainda não chegaram ao Homebrew ou ao apt, e esperar a entrada no gerenciador de pacotes pode levar semanas ou até meses**. O x eget busca direto do release oficial, então você roda a versão mais recente no mesmo dia em que a ferramenta é lançada.

Outra coisa que eu valorizo: os downloads do GitHub costumam ser bem lentos em certos ambientes de rede. Quando um download trava, o `x eget` recorre automaticamente ao hosting acelerado do x-cmd — sem precisar configurar proxy ou mirror por conta própria.

O uso no dia a dia se resume a dois comandos:

- `x eget use <repo>` — instala em `~/.local/bin`
- `x eget upgrade --all` — atualiza todas as ferramentas instaladas via x eget para a versão mais recente com um único comando

O melhor de tudo: o x eget é um submódulo do conjunto de ferramentas do x-cmd, implementado em shell puro — sem sudo, zero dependências. Ele funciona na sua máquina local, em um servidor, em um contêiner ou em um pipeline de CI.

## Concluindo

Estas quatro ferramentas são a minha configuração atual: rtk para economizar tokens, abtop para monitorar, herdr para gerenciar os agents e x eget para cuidar das instalações. Se você ainda não testou nenhuma delas, dê uma experimentada.

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```
