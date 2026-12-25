---
url: /pt-pt/mod/pkg/link.md
---
# x pkg link

Ativa o pacote pkg globalmente, criando ligações simbólicas dos seus executáveis shim no diretório bin partilhado do pkg, que já está no PATH global

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pkg link add](#x-pkg-link-add) | Regista o pacote pkg especificado no ambiente global |
| [x pkg link rm](#x-pkg-link-rm) | Remove o registo do pacote pkg especificado no ambiente global |
| [x pkg link exist](#x-pkg-link-exist) | Verifica se o pacote pkg especificado está registado no ambiente global |
| [x pkg link ls](#x-pkg-link-ls) | Lista os pacotes pkg registados no ambiente global |


### x pkg link add

Regista o pacote pkg especificado no ambiente global


- **Utilização**:

```sh
x pkg link add [OPTIONS] <#1> <#2>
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


### x pkg link rm

Remove o registo do pacote pkg especificado no ambiente global


- **Utilização**:

```sh
x pkg link rm [OPTIONS] <#1> <#2>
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


### x pkg link exist

Verifica se o pacote pkg especificado está registado no ambiente global


- **Utilização**:

```sh
x pkg link exist [OPTIONS] <#1> <#2>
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


### x pkg link ls

Lista os pacotes pkg registados no ambiente global


- **Utilização**:

```sh
x pkg link ls [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por defeito X |
| `--sphereroot` |  | Caminho raiz do sphere, por defeito $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU a que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não forem especificados, são usados o sistema e a arquitetura de CPU do ambiente atual. |
