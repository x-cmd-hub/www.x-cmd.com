---
url: /pt-br/mod/pkg/path.md
---
# x pkg path

Habilita o pacote pkg adicionando seu diretório bin ao PATH do ambiente atual, com efeito apenas na sessão de shell atual

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pkg path --activate](#x-pkg-path-activate) | Registra o pacote pkg especificado no ambiente atual |
| [x pkg path --deactivate](#x-pkg-path-deactivate) | Remove o registro do pacote pkg especificado do ambiente atual |
| [x pkg path add](#x-pkg-path-add) | Registra o pacote pkg especificado no ambiente atual |
| [x pkg path rm](#x-pkg-path-rm) | Remove o registro do pacote pkg especificado do ambiente atual |


### x pkg path --activate

Registra o pacote pkg especificado no ambiente atual


- **Uso**:

```sh
x pkg path --activate [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por padrão X |
| `--sphereroot` |  | Caminho raiz do sphere, por padrão $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não especificado, será usado o sistema e a arquitetura de CPU do ambiente atual. |


### x pkg path --deactivate

Remove o registro do pacote pkg especificado do ambiente atual


- **Uso**:

```sh
x pkg path --deactivate [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por padrão X |
| `--sphereroot` |  | Caminho raiz do sphere, por padrão $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não especificado, será usado o sistema e a arquitetura de CPU do ambiente atual. |


### x pkg path add

Registra o pacote pkg especificado no ambiente atual


- **Uso**:

```sh
x pkg path add [OPTIONS] <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |
| `#2` | versão do pacote; se não especificada, é usada a versão padrão |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--sociality` |  | Defina a sociality do pacote pkg especificado, [app&#124;intrusive&#124;adaptive&#124;dev] |
| `--sphere` |  | Identificador do sphere, por padrão X |
| `--sphereroot` |  | Caminho raiz do sphere, por padrão $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não especificado, será usado o sistema e a arquitetura de CPU do ambiente atual. |


### x pkg path rm

Remove o registro do pacote pkg especificado do ambiente atual


- **Uso**:

```sh
x pkg path rm [OPTIONS] <#1> <#2>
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
