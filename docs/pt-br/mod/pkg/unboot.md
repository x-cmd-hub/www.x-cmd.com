---
url: /pt-br/mod/pkg/unboot.md
---
# x pkg unboot

Limpa as variáveis de ambiente definidas pelo módulo pkg para o pacote

## Exemplo

Limpa as variáveis de ambiente definidas pelo módulo pkg para o node

```sh
x pkg unboot node
```

## Uso

```sh
x pkg unboot [OPTIONS] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |
| `#2` | versão do pacote; se não especificada, é usada a versão padrão |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por padrão X |
| `--sphereroot` |  | Caminho raiz do sphere, por padrão $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não especificado, será usado o sistema e a arquitetura de CPU do ambiente atual. |
