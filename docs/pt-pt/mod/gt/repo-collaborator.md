---
url: /pt-pt/mod/gt/repo-collaborator.md
---
# x gt repo collaborator

gestão de colaboradores do repositório

## Exemplos

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <owner>/<repo>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt repo collaborator ls](#x-gt-repo-collaborator-ls) | Interface interativa para mostrar os repositórios dos colaboradores |
| [x gt repo collaborator ll](#x-gt-repo-collaborator-ll) | Listar colaboradores do repositório |
| [x gt repo collaborator add](#x-gt-repo-collaborator-add) | Adicionar colaborador ao repositório |
| [x gt repo collaborator edit](#x-gt-repo-collaborator-edit) | Editar a função do colaborador do repositório |
| [x gt repo collaborator rm](#x-gt-repo-collaborator-rm) | Remover colaborador do repositório |


### x gt repo collaborator ls

Interface interativa para mostrar os repositórios dos colaboradores


- **Exemplos**:

Interface interativa para mostrar os colaboradores do repositório atual

```sh
x gt repo collaborator ls --repo <repo>
```

Interface interativa para mostrar os colaboradores do repositório da organização &lt;org_path&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Utilização**:

```sh
x gt repo collaborator ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON em bruto |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x gt repo collaborator ll

Listar colaboradores do repositório


- **Exemplos**:

Listar os colaboradores do repositório do utilizador atual

```sh
x gt repo collaborator ls --repo <repo>
```

Listar os colaboradores do repositório da organização &lt;org_path&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Utilização**:

```sh
x gt repo collaborator ll [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON em bruto |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x gt repo collaborator add

Adicionar colaborador ao repositório


- **Exemplos**:

Adicionar &lt;user&gt; como colaborador de &lt;org&gt;/&lt;repo&gt;, com permissão push

```sh
x gt repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Utilização**:

```sh
x gt repo collaborator add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de início de sessão do utilizador |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--permission`, `-p` | permissão do colaborador |
| `--repo`, `-r` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo collaborator edit

Editar a função do colaborador do repositório



::: danger
Limitado pela interface do Gitee, as permissões pessoais não podem ser alteradas
:::


- **Exemplos**:

Alterar a permissão do colaborador &lt;user&gt; de &lt;org&gt;/&lt;repo&gt; para push

```sh
x gt repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Utilização**:

```sh
x gt repo collaborator edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de início de sessão do utilizador |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--permission`, `-p` &lt;pull,push,admin&gt; | permissão do colaborador |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo collaborator rm

Remover colaborador do repositório


- **Utilização**:

```sh
x gt repo collaborator rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de início de sessão do utilizador |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--yes`, `-y` | Ignorar a confirmação de remoção |
