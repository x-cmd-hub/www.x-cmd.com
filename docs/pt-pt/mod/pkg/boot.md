---
url: /pt-pt/mod/pkg/boot.md
---
# x pkg boot

Define as variáveis de ambiente necessárias para o pacote, como JAVA_HOME para java

## Exemplos

Define as variáveis de ambiente necessárias para o node

```sh
x pkg boot node
```

## Utilização

```sh
x pkg boot [OPTIONS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |
| `#2` | versão do pacote; se não for especificada, é usada a versão predefinida |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por defeito X |
| `--sphereroot` |  | Caminho raiz do sphere, por defeito $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU a que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não forem especificados, são usados o sistema e a arquitetura de CPU do ambiente atual. |
