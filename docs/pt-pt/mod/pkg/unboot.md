---
url: /pt-pt/mod/pkg/unboot.md
---
# x pkg unboot

Limpa as variáveis de ambiente definidas pelo módulo pkg para o pacote

## Exemplos

Limpa as variáveis de ambiente definidas pelo módulo pkg para o node

```sh
x pkg unboot node
```

## Utilização

```sh
x pkg unboot [OPTIONS] <#1> <#2>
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
