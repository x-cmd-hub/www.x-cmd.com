---
url: /pt-br/mod/claude/use.md
---
# x claude use

Configure o claude-code para usar um provedor de modelos de terceiros especificado


::: tip Use o comando `use` para mudar o claude-code para um provedor de modelos de terceiros (por exemplo, DeepSeek, Kimi, etc.).
Este comando modifica ~/.claude/settings.json para definir as variáveis de ambiente adequadas.

Provedores suportados: ds/deepseek, kimi, mm/minimax, mt/mthreads, glm/zhipu, sili, openrouter, doubao, ali, baidu, tencent, custom/other



Escolhendo a abordagem certa:
- Para uso sob demanda com diferentes modelos, use comandos como `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter), etc. Esses comandos obtêm a api key do módulo correspondente e executam o claude-code diretamente
- Se quiser que o comando `claude` use sempre um provedor específico (por exemplo, usar sempre Zhipu glm ao executar `claude`), use `x claude use glm`, que grava a configuração em ~/.claude/settings.json
- Se quiser usar um provedor específico apenas para o projeto atual, use `x claude use --project glm`, que grava a configuração em .claude/settings.local.json do projeto atual
:::


## Exemplo

Configurar o claude-code para usar o modelo DeepSeek V4 (global)

```sh
x claude use ds
```

Usar o modelo Zhipu glm para o projeto atual (somente no nível do projeto)

```sh
x claude use --project glm
```

Usar o modelo MiniMax no projeto atual (somente no nível do projeto)

```sh
x claude use --project mm
```

Configurar o claude-code para usar o Xiaomi Token Plan

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

Configure o claude-code para usar o serviço local do ollama com o modelo gpt-oss:20b

```sh
x claude use other "http://localhost:11434" "ollama" "gpt-oss:20b"
```

## Uso

```sh
x claude use [FLAGS] <#1> <#2> <#3> <#4> <#5>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do provedor de modelos<br>`ds` &#124; `deepseek` &#124; `kimi` &#124; `mm` &#124; `minimax` ... |
| `#2` | URL do endpoint de API personalizado |
| `#3` | Chave de API |
| `#4` | Nome do modelo |
| `#5` | Nome do modelo rápido (opcional, por padrão o nome do modelo) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--project`, `-p` | Gravar a configuração no settings.local.json do projeto (.claude/settings.local.json) em vez do global |
