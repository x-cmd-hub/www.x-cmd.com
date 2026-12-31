---
url: /pt-br/mod/pkg/boot.md
---
# x pkg boot

Define as variáveis de ambiente necessárias para o pacote, como JAVA_HOME para java

## Exemplo

Defina as variáveis de ambiente necessárias para o node

```sh
x pkg boot node
```

## Uso

```sh
x pkg boot [OPTIONS] <#1> <#2>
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
