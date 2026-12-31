---
url: /pt-br/mod/gt/repo-collaborator.md
---
# x gt repo collaborator

gestão de colaboradores do repositório

## Exemplo

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <owner>/<repo>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gt repo collaborator ls](#x-gt-repo-collaborator-ls) | Interface interativa para mostrar os repositórios dos colaboradores |
| [x gt repo collaborator ll](#x-gt-repo-collaborator-ll) | Listar colaboradores do repositório |
| [x gt repo collaborator add](#x-gt-repo-collaborator-add) | Adicionar colaborador ao repositório |
| [x gt repo collaborator edit](#x-gt-repo-collaborator-edit) | Editar a função do colaborador do repositório |
| [x gt repo collaborator rm](#x-gt-repo-collaborator-rm) | Remover colaborador do repositório |


### x gt repo collaborator ls

Interface interativa para mostrar os repositórios dos colaboradores


- **Exemplo**:

Interface interativa para mostrar os colaboradores do repositório atual

```sh
x gt repo collaborator ls --repo <repo>
```

Interface interativa para mostrar os colaboradores do repositório da organização &lt;org_path&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Uso**:

```sh
x gt repo collaborator ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON brutos |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x gt repo collaborator ll

Listar colaboradores do repositório


- **Exemplo**:

Listar os colaboradores do repositório do usuário atual

```sh
x gt repo collaborator ls --repo <repo>
```

Listar os colaboradores do repositório da organização &lt;org_path&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Uso**:

```sh
x gt repo collaborator ll [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON brutos |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x gt repo collaborator add

Adicionar colaborador ao repositório


- **Exemplo**:

Adicionar &lt;user&gt; como colaborador de &lt;org&gt;/&lt;repo&gt;, com permissão push

```sh
x gt repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x gt repo collaborator add [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--permission`, `-p` | permissão do colaborador |
| `--repo`, `-r` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo collaborator edit

Editar a função do colaborador do repositório



::: danger
Limitado pela interface do Gitee, as permissões pessoais não podem ser alteradas
:::


- **Exemplo**:

Alterar a permissão do colaborador &lt;user&gt; de &lt;org&gt;/&lt;repo&gt; para push

```sh
x gt repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x gt repo collaborator edit|ed [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--permission`, `-p` &lt;pull,push,admin&gt; | permissão do colaborador |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo collaborator rm

Remover colaborador do repositório


- **Uso**:

```sh
x gt repo collaborator rm [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--yes`, `-y` | Ignorar a confirmação de remoção |
