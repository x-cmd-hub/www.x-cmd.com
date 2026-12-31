---
url: /pt-br/mod/pkg/link.md
---
# x pkg link

Habilita o pacote pkg globalmente, criando links simbólicos de seus executáveis shim no diretório bin compartilhado do pkg, que já está no PATH global

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pkg link add](#x-pkg-link-add) | Registra o pacote pkg especificado no ambiente global |
| [x pkg link rm](#x-pkg-link-rm) | Remove o registro do pacote pkg especificado no ambiente global |
| [x pkg link exist](#x-pkg-link-exist) | Verifica se o pacote pkg especificado está registrado no ambiente global |
| [x pkg link ls](#x-pkg-link-ls) | Liste os pacotes pkg registrados no ambiente global |


### x pkg link add

Registra o pacote pkg especificado no ambiente global


- **Uso**:

```sh
x pkg link add [OPTIONS] <#1> <#2>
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


### x pkg link rm

Remove o registro do pacote pkg especificado no ambiente global


- **Uso**:

```sh
x pkg link rm [OPTIONS] <#1> <#2>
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


### x pkg link exist

Verifica se o pacote pkg especificado está registrado no ambiente global


- **Uso**:

```sh
x pkg link exist [OPTIONS] <#1> <#2>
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


### x pkg link ls

Liste os pacotes pkg registrados no ambiente global


- **Uso**:

```sh
x pkg link ls [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por padrão X |
| `--sphereroot` |  | Caminho raiz do sphere, por padrão $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não especificado, será usado o sistema e a arquitetura de CPU do ambiente atual. |
