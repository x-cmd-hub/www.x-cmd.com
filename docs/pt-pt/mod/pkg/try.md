---
url: /pt-pt/mod/pkg/try.md
---
# x pkg try

Define o pacote especificado para ser testado no contexto da sessão de shell atual

## Exemplos

Usar a versão predefinida do jq na sessão de shell atual

```sh
x pkg try jq
```

Usar a versão predefinida do bun e a versão 1.17.13 do go na sessão de shell atual

```sh
x pkg try bun go=1.17.13
```

## Utilização

```sh
x pkg try [OPTIONS] <#n>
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
