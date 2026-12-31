---
url: /pt-br/mod/agent/--cfg.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cfg

Configuração persistente (gravada em arquivo, válida entre sessões de shell)


::: info Opções de configuração principais:
- zero_harness: ferramenta de IA padrão (às vezes chamada internamente de "harness")



Família Claude: claude, claude-openrouter, claude-deepseek, claude-kimi, claude-moonshot, claude-zhipu, claude-siliconflow, claude-doubao, claude-mthreads, claude-minimax, claude-ali, claude-baidu, claude-tencent

Outras: codex, codex-ds, cursor, gemini-cli, opencode, kimi-cli, x-chat
:::


## Exemplo

Exemplo: definir Claude como ferramenta padrão

```sh
x agent --cfg zero_harness=claude
```

Exemplo: ver a configuração atual

```sh
x agent --cfg cat
```

Exemplo: redefinir toda a configuração

```sh
x agent --cfg clear
```

## Uso

```sh
x agent --cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `zero_harness=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x agent --cfg clear](#x-agent-cfg-clear) | Limpa toda a configuração e restaura os valores padrão |
| [x agent --cfg cat](#x-agent-cfg-cat) | Exibe os valores de configuração atualmente salvos |


### x agent --cfg clear

Limpa toda a configuração e restaura os valores padrão


- **Uso**:

```sh
x agent --cfg clear
```

### x agent --cfg cat

Exibe os valores de configuração atualmente salvos


- **Uso**:

```sh
x agent --cfg cat
```