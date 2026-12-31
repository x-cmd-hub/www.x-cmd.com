---
url: /pt-br/mod/env/unuse.md
---
# x env unuse

Remover o pacote especificado do ambiente do usuário. Com base em `x pkg unuse`.

## Exemplo

Cancelar bun e go usados por `use`

```sh
x env unuse bun go
```

## Uso

```sh
x env unuse [OPTIONS] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Aplicativo pkg e sua versão, formato: &lt;nome do pacote&gt;=&lt;número da versão&gt; |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por padrão X |
| `--sphereroot` |  | Caminho raiz do sphere, por padrão $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não especificado, será usado o sistema e a arquitetura de CPU do ambiente atual. |
