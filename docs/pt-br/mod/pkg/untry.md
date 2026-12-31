---
url: /pt-br/mod/pkg/untry.md
---
# x pkg untry

Cancela o pacote que está sendo testado no ambiente da sessão de shell

## Exemplo

Cancelar bun e go do try na sessão de shell atual

```sh
x pkg untry bun go
```

## Uso

```sh
x pkg untry [OPTIONS] <#n>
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
