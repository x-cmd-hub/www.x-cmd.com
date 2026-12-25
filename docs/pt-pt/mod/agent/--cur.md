---
url: /pt-pt/mod/agent/--cur.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cur

Configuração temporária (apenas para a sessão de shell atual, não gravada em ficheiro)


::: info `--cur` permite mudar temporariamente a ferramenta de IA apenas para a sessão atual do terminal.
Substitui o --cfg sem alterar as predefinições guardadas.

Exemplo: `x agent --cur set zero_harness=codex` e depois `x agent request "test"` — usa codex sem alterar as predefinições
:::


## Exemplos

Exemplo: mudar temporariamente para kimi-cli (apenas no terminal atual)

```sh
x agent --cur set zero_harness=kimi-cli
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x agent --cur set](#x-agent-cur-set) | Definir valores de configuração temporários |


### x agent --cur set

Definir valores de configuração temporários


- **Utilização**:

```sh
x agent --cur set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `zero_harness=` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x agent --cur set zero_harness=](#x-agent-cur-set-zero-harness) | Ferramenta de IA predefinida temporária |


### x agent --cur set zero_harness=

Ferramenta de IA predefinida temporária


- **Utilização**:

```sh
x agent --cur set zero_harness=
```