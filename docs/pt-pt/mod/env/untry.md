---
url: /pt-pt/mod/env/untry.md
---
# x env untry

Remover o pacote especificado da sessão de shell atual. Com base em `x pkg untry`.

## Exemplos

Cancelar bun e go do `try` na sessão de shell atual

```sh
x env untry bun go
```

## Utilização

```sh
x env untry [OPTIONS] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Aplicação pkg e a sua versão, formato: &lt;nome do pacote&gt;=&lt;número da versão&gt; |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por defeito X |
| `--sphereroot` |  | Caminho raiz do sphere, por defeito $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU a que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não forem especificados, são usados o sistema e a arquitetura de CPU do ambiente atual. |
