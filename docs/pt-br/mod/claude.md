---
url: /pt-br/mod/claude.md
---
# x claude

claude-code é um agente de programação de IA baseado em terminal desenvolvido pela Anthropic.

Impulsionado pelos modelos Claude Opus ou Sonnet, permite busca semântica na base de código, geração de patches, execução de comandos e operações Git por meio de linguagem natural.

Suporta fluxos de trabalho com subagentes para tarefas paralelizadas e aumenta a produtividade do desenvolvedor diretamente pela linha de comando.

Projeto: https://github.com/anthropics/claude-code


::: tip x-cmd oferece várias formas de executar o claude-code com modelos de terceiros:
- Sob demanda: use comandos como `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter) para obter a chave de API do módulo correspondente e executar o claude-code diretamente
- Configuração global: use `x claude use glm` para gravar a configuração em ~/.claude/settings.json; depois executar `claude` diretamente usará esse modelo
- Configuração do projeto: use `x claude use --project glm` para gravar a configuração em .claude/settings.local.json do projeto atual, afetando apenas esse projeto
:::


## Exemplo

Usar o Claude Code

```sh
x claude
```

Iniciar o app FZF para navegar e gerenciar interativamente as sessões locais

```sh
x claude sess
```

Remover a assinatura automática de coautor do Claude Code dos commits

```sh
x claude attribution rm
```

Configurar a statusline do Claude Code com o tema el (padrão)

```sh
x claude stl setup
```

Mostre o uso de tokens e os custos dos últimos 7 dias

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

## Uso

```sh
x claude [FLAGS] [SUB_COMMAND]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yolo` | Aprovar automaticamente todas as operações (alias de --dangerously-skip-permissions) |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x claude use](/pt-br/mod/claude/use.md) | Configure o claude-code para usar um provedor de modelos de terceiros especificado |
| [x claude unuse](/pt-br/mod/claude/unuse.md) | Remover a configuração do provedor de modelos de terceiros do claude-code e voltar para a API padrão da Anthropic |
| [x claude openrouter](/pt-br/mod/claude/openrouter.md) | Iniciar o claude-code e acessar modelos de IA via OpenRouter |
| [x claude deepseek](/pt-br/mod/claude/deepseek.md) | Iniciar claude-code e conectar ao modelo DeepSeek. |
| [x claude kimi](/pt-br/mod/claude/kimi.md) | Inicie o claude-code e conecte-se ao modelo de código do kimi. |
| [x claude moonshot](/pt-br/mod/claude/moonshot.md) | Inicie o claude-code e conecte-se ao modelo Moonshot AI. |
| [x claude zhipu](/pt-br/mod/claude/zhipu.md) | Iniciar claude-code e conectar ao modelo zhipu. |
| [x claude siliconflow](/pt-br/mod/claude/siliconflow.md) | Inicie o claude-code e conecte-se ao modelo de API do SiliconCloud. |
| [x claude doubao](/pt-br/mod/claude/doubao.md) | Inicie o claude-code e conecte-se ao modelo doubao. |
| [x claude ali](/pt-br/mod/claude/ali.md) | Iniciar claude-code e conectar ao modelo Aliyun Bailian. |
| [x claude baidu](/pt-br/mod/claude/baidu.md) | Inicie o claude-code e conecte-se ao modelo Baidu Qianfan. |
| [x claude tencent](/pt-br/mod/claude/tencent.md) | Inicie o claude-code e conecte-se ao modelo Tencent Cloud. |
| [x claude mthreads](/pt-br/mod/claude/mthreads.md) | Iniciar claude-code e conectar ao modelo MOORE THREADS. |
| [x claude minimax](/pt-br/mod/claude/minimax.md) | Inicie o claude-code e conecte-se ao modelo MiniMax. |
| [x claude skill](/pt-br/mod/claude/skill.md) | Gerenciar as Skill do Claude |
| [x claude statusline](/pt-br/mod/claude/statusline.md) | Gerencie o componente da linha de status do Claude Code (equivalente a `x theme statusline`) |
| [x claude usage](/pt-br/mod/claude/usage.md) | Analise o uso de tokens e os custos |
| [x claude session](/pt-br/mod/claude/session.md) | Gerenciar as sessões locais do Claude Code |
| [x claude create](/pt-br/mod/claude/create.md) | Inicializar a criação de plugins, skills, hooks etc. para o Claude Code |
| [x claude setting](/pt-br/mod/claude/setting.md) | Gerenciar o arquivo de configuração das configurações locais do Claude Code |
| [x claude attribution](/pt-br/mod/claude/attribution.md) | Gerenciar a configuração de atribuição de conteúdo gerado por IA |
