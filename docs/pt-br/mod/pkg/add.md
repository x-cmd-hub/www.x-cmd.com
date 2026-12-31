---
url: /pt-br/mod/pkg/add.md
---
# x pkg add

Instala e implanta o pacote especificado

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pkg add --prebuild](#x-pkg-add-prebuild) | Baixe e migre o pacote especificado já compilado e empacotado |


### x pkg add --prebuild

Baixe e migre o pacote especificado já compilado e empacotado


- **Uso**:

```sh
x pkg add --prebuild [OPTIONS] <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |
| `#2` | versão do pacote; se não especificada, é usada a versão padrão |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por padrão X |
| `--sphereroot` |  | Caminho raiz do sphere, por padrão $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não especificado, será usado o sistema e a arquitetura de CPU do ambiente atual. |
