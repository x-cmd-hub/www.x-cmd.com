---
url: /pt-pt/mod/pkg/untry.md
---
# x pkg untry

Cancela o pacote que está a ser testado no ambiente da sessão de shell

## Exemplos

Cancelar o try de bun e go na sessão de shell atual

```sh
x pkg untry bun go
```

## Utilização

```sh
x pkg untry [OPTIONS] <#n>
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
