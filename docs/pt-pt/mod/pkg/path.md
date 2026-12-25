---
url: /pt-pt/mod/pkg/path.md
---
# x pkg path

Ativa o pacote pkg adicionando o seu diretório bin ao PATH do ambiente atual, com efeito apenas na sessão de shell atual

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pkg path --activate](#x-pkg-path-activate) | Regista o pacote pkg especificado no ambiente atual |
| [x pkg path --deactivate](#x-pkg-path-deactivate) | Remove o registo do pacote pkg especificado do ambiente atual |
| [x pkg path add](#x-pkg-path-add) | Regista o pacote pkg especificado no ambiente atual |
| [x pkg path rm](#x-pkg-path-rm) | Remove o registo do pacote pkg especificado do ambiente atual |


### x pkg path --activate

Regista o pacote pkg especificado no ambiente atual


- **Utilização**:

```sh
x pkg path --activate [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por defeito X |
| `--sphereroot` |  | Caminho raiz do sphere, por defeito $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU a que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não forem especificados, são usados o sistema e a arquitetura de CPU do ambiente atual. |


### x pkg path --deactivate

Remove o registo do pacote pkg especificado do ambiente atual


- **Utilização**:

```sh
x pkg path --deactivate [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por defeito X |
| `--sphereroot` |  | Caminho raiz do sphere, por defeito $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU a que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não forem especificados, são usados o sistema e a arquitetura de CPU do ambiente atual. |


### x pkg path add

Regista o pacote pkg especificado no ambiente atual


- **Utilização**:

```sh
x pkg path add [OPTIONS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |
| `#2` | versão do pacote; se não for especificada, é usada a versão predefinida |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--sociality` |  | Define a sociality do pacote pkg especificado, [app&#124;intrusive&#124;adaptive&#124;dev] |
| `--sphere` |  | Identificador do sphere, por defeito X |
| `--sphereroot` |  | Caminho raiz do sphere, por defeito $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU a que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não forem especificados, são usados o sistema e a arquitetura de CPU do ambiente atual. |


### x pkg path rm

Remove o registo do pacote pkg especificado do ambiente atual


- **Utilização**:

```sh
x pkg path rm [OPTIONS] <#1> <#2>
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
