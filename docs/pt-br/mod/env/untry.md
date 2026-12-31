---
url: /pt-br/mod/env/untry.md
---
# x env untry

Remover o pacote especificado da sessão de shell atual. Com base em `x pkg untry`.

## Exemplo

Cancelar bun e go do `try` na sessão de shell atual

```sh
x env untry bun go
```

## Uso

```sh
x env untry [OPTIONS] <#n>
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
