---
url: /pt-pt/mod/claude.md
---
# x claude

claude-code é um agente de programação de IA baseado no terminal desenvolvido pela Anthropic.

Com os modelos Claude Opus ou Sonnet, permite pesquisa semântica na base de código, geração de patches, execução de comandos e operações Git através de linguagem natural.

Tem suporte a fluxos de trabalho com subagentes para tarefas paralelizadas e aumenta a produtividade do programador diretamente a partir da linha de comandos.

Projeto: https://github.com/anthropics/claude-code


::: tip x-cmd oferece várias formas de executar o claude-code com modelos de terceiros:
- A pedido: usa comandos como `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter) para obter a chave de API do módulo correspondente e executar o claude-code diretamente
- Configuração global: usa `x claude use glm` para gravar a configuração em ~/.claude/settings.json; depois, executar `claude` diretamente usará esse modelo
- Configuração do projeto: usa `x claude use --project glm` para gravar a configuração em .claude/settings.local.json do projeto atual, afetando apenas esse projeto
:::


## Exemplos

Usar o Claude Code

```sh
x claude
```

Iniciar a aplicação FZF para navegar e gerir interativamente as sessões locais

```sh
x claude sess
```

Remover dos commits a assinatura automática de coautor do Claude Code

```sh
x claude attribution rm
```

Configurar a statusline do Claude Code com o tema el (predefinido)

```sh
x claude stl setup
```

Mostra a utilização de tokens e os custos dos últimos 7 dias

```sh
x claude usage
```

Iniciar o claude-code e conectar ao modelo DeepSeek V4.

```sh
x claude ds
```

Configurar o claude-code para usar o MiniMax Coding Plan

```sh
x claude use minimax
```

Configurar o claude-code para usar o Xiaomi Token Plan

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

## Utilização

```sh
x claude [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yolo` | Aprovar automaticamente todas as operações (alias de --dangerously-skip-permissions) |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claude use](/pt-pt/mod/claude/use.md) | Configura o claude-code para usar um provider de modelos de terceiros especificado |
| [x claude unuse](/pt-pt/mod/claude/unuse.md) | Remover a configuração do provider de modelos de terceiros do claude-code e voltar à API predefinida da Anthropic |
| [x claude openrouter](/pt-pt/mod/claude/openrouter.md) | Iniciar o claude-code e aceder a modelos de IA via OpenRouter |
| [x claude deepseek](/pt-pt/mod/claude/deepseek.md) | Iniciar o claude-code e conectar ao modelo DeepSeek. |
| [x claude kimi](/pt-pt/mod/claude/kimi.md) | Inicia o claude-code e conecta-te ao modelo de código do kimi. |
| [x claude moonshot](/pt-pt/mod/claude/moonshot.md) | Inicia o claude-code e conecta-te ao modelo Moonshot AI. |
| [x claude zhipu](/pt-pt/mod/claude/zhipu.md) | Iniciar o claude-code e conectar ao modelo zhipu. |
| [x claude siliconflow](/pt-pt/mod/claude/siliconflow.md) | Inicia o claude-code e conecta-te ao modelo de API do SiliconCloud. |
| [x claude doubao](/pt-pt/mod/claude/doubao.md) | Inicia o claude-code e conecta-te ao modelo doubao. |
| [x claude ali](/pt-pt/mod/claude/ali.md) | Iniciar o claude-code e conectar ao modelo Aliyun Bailian. |
| [x claude baidu](/pt-pt/mod/claude/baidu.md) | Inicia o claude-code e conecta-te ao modelo Baidu Qianfan. |
| [x claude tencent](/pt-pt/mod/claude/tencent.md) | Inicia o claude-code e conecta-te ao modelo Tencent Cloud. |
| [x claude mthreads](/pt-pt/mod/claude/mthreads.md) | Iniciar o claude-code e conectar ao modelo MOORE THREADS. |
| [x claude minimax](/pt-pt/mod/claude/minimax.md) | Inicia o claude-code e conecta-te ao modelo MiniMax. |
| [x claude skill](/pt-pt/mod/claude/skill.md) | Gerir as Skill do Claude |
| [x claude statusline](/pt-pt/mod/claude/statusline.md) | Gere o componente da linha de estado do Claude Code (equivalente a `x theme statusline`) |
| [x claude usage](/pt-pt/mod/claude/usage.md) | Analisa a utilização de tokens e os custos |
| [x claude session](/pt-pt/mod/claude/session.md) | Gerir as sessões locais do Claude Code |
| [x claude create](/pt-pt/mod/claude/create.md) | Inicializar a criação de plugins, skills, hooks etc. para o Claude Code |
| [x claude setting](/pt-pt/mod/claude/setting.md) | Gerir o ficheiro de configuração das definições locais do Claude Code |
| [x claude attribution](/pt-pt/mod/claude/attribution.md) | Gerir a configuração de atribuição de conteúdo gerado por IA |
