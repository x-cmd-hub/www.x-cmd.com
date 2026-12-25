---
url: /pt-pt/mod/agent/--cfg.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cfg

Configuração persistente (gravada em ficheiro, válida entre sessões de shell)


::: info Principais opções de configuração:
- zero_harness: ferramenta de IA predefinida (por vezes chamada internamente “harness”)



Família Claude: claude, claude-openrouter, claude-deepseek, claude-kimi, claude-moonshot, claude-zhipu, claude-siliconflow, claude-doubao, claude-mthreads, claude-minimax, claude-ali, claude-baidu, claude-tencent

Outras: codex, codex-ds, cursor, gemini-cli, opencode, kimi-cli, x-chat
:::


## Exemplos

Exemplo: definir Claude como ferramenta predefinida

```sh
x agent --cfg zero_harness=claude
```

Exemplo: ver a configuração atual

```sh
x agent --cfg cat
```

Exemplo: repor toda a configuração

```sh
x agent --cfg clear
```

## Utilização

```sh
x agent --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `zero_harness=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x agent --cfg clear](#x-agent-cfg-clear) | Limpa toda a configuração e repõe os valores predefinidos |
| [x agent --cfg cat](#x-agent-cfg-cat) | Mostra os valores de configuração atualmente guardados |


### x agent --cfg clear

Limpa toda a configuração e repõe os valores predefinidos


- **Utilização**:

```sh
x agent --cfg clear
```

### x agent --cfg cat

Mostra os valores de configuração atualmente guardados


- **Utilização**:

```sh
x agent --cfg cat
```