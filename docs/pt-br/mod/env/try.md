---
url: /pt-br/mod/env/try.md
---
# x env try

Usar o pacote especificado temporariamente na sessão de shell atual. Com base em `x pkg try`.

## Exemplo

Usar a versão padrão do jq na sessão de shell atual

```sh
x env try jq
```

Usar a versão padrão do bun e a versão 1.17.13 do go na sessão de shell atual

```sh
x env try bun go=1.17.13
```

## Uso

```sh
x env try [OPTIONS] <#n>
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
