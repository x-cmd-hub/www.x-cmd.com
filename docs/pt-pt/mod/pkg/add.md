---
url: /pt-pt/mod/pkg/add.md
---
# x pkg add

Instala e implanta o pacote especificado

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pkg add --prebuild](#x-pkg-add-prebuild) | Descarrega e migra o pacote especificado já compilado e empacotado |


### x pkg add --prebuild

Descarrega e migra o pacote especificado já compilado e empacotado


- **Utilização**:

```sh
x pkg add --prebuild [OPTIONS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |
| `#2` | versão do pacote; se não for especificada, é usada a versão predefinida |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por defeito X |
| `--sphereroot` |  | Caminho raiz do sphere, por defeito $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU a que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não forem especificados, são usados o sistema e a arquitetura de CPU do ambiente atual. |
