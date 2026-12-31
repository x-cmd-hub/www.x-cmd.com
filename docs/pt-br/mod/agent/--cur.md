---
url: /pt-br/mod/agent/--cur.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cur

Configuração temporária (apenas para a sessão de shell atual, não gravada em arquivo)


::: info `--cur` permite mudar temporariamente a ferramenta de IA apenas para a sessão atual do terminal.
Ele substitui o --cfg sem alterar os padrões salvos.

Exemplo: `x agent --cur set zero_harness=codex` e depois `x agent request "test"` — usa codex sem alterar os padrões
:::


## Exemplo

Exemplo: mudar temporariamente para kimi-cli (apenas o terminal atual)

```sh
x agent --cur set zero_harness=kimi-cli
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x agent --cur set](#x-agent-cur-set) | Definir valores de configuração temporários |


### x agent --cur set

Definir valores de configuração temporários


- **Uso**:

```sh
x agent --cur set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `zero_harness=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x agent --cur set zero_harness=](#x-agent-cur-set-zero-harness) | Ferramenta de IA padrão temporária |


### x agent --cur set zero_harness=

Ferramenta de IA padrão temporária


- **Uso**:

```sh
x agent --cur set zero_harness=
```