---
url: /pt-pt/mod/env/unuse.md
---
# x env unuse

Remover o pacote especificado do ambiente do utilizador. Com base em `x pkg unuse`.

## Exemplos

Cancelar bun e go usados por `use`

```sh
x env unuse bun go
```

## Utilização

```sh
x env unuse [OPTIONS] <#n>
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
