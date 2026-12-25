---
url: /pt-pt/mod/claude/use.md
---
# x claude use

Configura o claude-code para usar um provider de modelos de terceiros especificado


::: tip Usa o comando `use` para mudar o claude-code para um provider de modelos de terceiros (por exemplo, DeepSeek, Kimi, etc.).
Este comando modifica ~/.claude/settings.json para definir as variáveis de ambiente adequadas.

Providers suportados: ds/deepseek, kimi, mm/minimax, mt/mthreads, glm/zhipu, sili, openrouter, doubao, ali, baidu, tencent, custom/other



Escolher a abordagem certa:
- Para utilização a pedido com diferentes modelos, usa comandos como `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter), etc. Estes comandos obtêm a api key do módulo correspondente e executam o claude-code diretamente
- Se quiseres que o comando `claude` use sempre um provider específico (por exemplo, usar sempre o Zhipu glm ao executar `claude`), usa `x claude use glm`, que grava a configuração em ~/.claude/settings.json
- Se quiseres usar um provider específico apenas no projeto atual, usa `x claude use --project glm`, que grava a configuração em .claude/settings.local.json do projeto atual
:::


## Exemplos

Configurar o claude-code para usar o modelo DeepSeek V4 (global)

```sh
x claude use ds
```

Usar o modelo Zhipu glm no projeto atual (apenas ao nível do projeto)

```sh
x claude use --project glm
```

Usar o modelo MiniMax no projeto atual (apenas ao nível do projeto)

```sh
x claude use --project mm
```

Configurar o claude-code para usar o Xiaomi Token Plan

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

Configura o claude-code para usar o serviço local do ollama com o modelo gpt-oss:20b

```sh
x claude use other "http://localhost:11434" "ollama" "gpt-oss:20b"
```

## Utilização

```sh
x claude use [FLAGS] <#1> <#2> <#3> <#4> <#5>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do provider de modelos<br>`ds` &#124; `deepseek` &#124; `kimi` &#124; `mm` &#124; `minimax` ... |
| `#2` | URL do endpoint de API personalizado |
| `#3` | Chave de API |
| `#4` | Nome do modelo |
| `#5` | Nome do modelo rápido (opcional, por defeito o nome do modelo) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--project`, `-p` | Gravar a configuração no settings.local.json do projeto (.claude/settings.local.json) em vez do global |
