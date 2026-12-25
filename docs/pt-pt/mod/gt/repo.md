---
url: /pt-pt/mod/gt/repo.md
---
# x gt repo

Gestão de repositórios

## Exemplos

Saída dos repositórios do utilizador atual como lista

```sh
x gt repo ll
```

Interface interativa para mostrar os repositórios do utilizador atual

```sh
x gt repo ls
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt repo ls](#x-gt-repo-ls) | Interface interativa para mostrar os repositórios por proprietário |
| [x gt repo browse](#x-gt-repo-browse) | Abrir o repositório no navegador web |
| [x gt repo ll](#x-gt-repo-ll) | Listar repositório |
| [x gt repo create](#x-gt-repo-create) | Criar repositório |
| [x gt repo edit](#x-gt-repo-edit) | Editar a configuração do repositório |
| [x gt repo rename](#x-gt-repo-rename) | Renomear repositório |
| [x gt repo info](#x-gt-repo-info) | Mostrar informação detalhada do repositório |
| [x gt repo rm](#x-gt-repo-rm) | Remover repositório |
| [x gt repo clear](#x-gt-repo-clear) | Limpar repositório |
| [x gt repo cl](#x-gt-repo-cl) | Clonar repositório do Gitee |
| [x gt repo fork](#x-gt-repo-fork) | Bifurcar repositório do Gitee |
| [x gt repo apply](#x-gt-repo-apply) | Gerir o repositório por configuração declarativa |
| [x gt repo collaborator](/pt-pt/mod/gt/repo-collaborator.md) | gestão de colaboradores do repositório |
| [x gt repo pr](/pt-pt/mod/gt/repo-pr.md) | gestão de pull requests do repositório |
| [x gt repo issue](/pt-pt/mod/gt/repo-issue.md) | gestão de issues do repositório |
| [x gt repo tag](/pt-pt/mod/gt/repo-tag.md) | gestão de etiquetas do repositório |
| [x gt repo push](/pt-pt/mod/gt/repo-push.md) | gestão de regras de push do repositório |
| [x gt repo hook](/pt-pt/mod/gt/repo-hook.md) | gestão de webhooks do repositório |
| [x gt repo page](/pt-pt/mod/gt/repo-page.md) | gestão de páginas do repositório |
| [x gt repo commit](/pt-pt/mod/gt/repo-commit.md) | gestão de commits do repositório |
| [x gt repo branch](/pt-pt/mod/gt/repo-branch.md) | gestão de ramos do repositório |
| [x gt repo release](/pt-pt/mod/gt/repo-release.md) | gestão de versões do repositório |


### x gt repo ls

Interface interativa para mostrar os repositórios por proprietário



`x gt repo ls` é um açúcar de múltiplos comandos para usar com facilidade
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`



Se precisar de mais opções de controlo, por favor use-os diretamente


- **Exemplos**:

Interface interativa para mostrar os repositórios do utilizador atual

```sh
x gt repo ls
```

Interface interativa para mostrar os repositórios de &lt;org_path&gt;

```sh
x gt repo ls <org_path>
```

- **Utilização**:

```sh
x gt repo ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (ownerPath padrão: utilizador atual) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |


### x gt repo browse

Abrir o repositório no navegador web



::: tip Pode-se especificar a variável de ambiente `BROWSER` para usar um navegador ao abrir
`BROWSER = "open -a '/Applications/Google Chrome.app'"`
:::


- **Utilização**:

```sh
x gt repo browse|b <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


### x gt repo ll

Listar repositórios por proprietário



`x gt repo ls` é um açúcar de múltiplos comandos para usar com facilidade
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`

Se precisares de mais opções de controlo ou de usar em scripts, usa-os diretamente


- **Exemplos**:

Saída dos repositórios do utilizador atual como lista

```sh
x gt repo ls
```

Saída dos repositórios de &lt;org_path&gt; como lista

```sh
x gt repo ls <org_path>
```

- **Utilização**:

```sh
x gt repo ll [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (ownerPath padrão: utilizador atual) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo create

Criar repositório



`x gt repo create` é um açúcar de múltiplos comandos para usar com facilidade
* `x gt user repo create`
* `x gt org repo create`
* `x gt enterprise repo create`

Se precisares de mais opções de controlo ou de usar em scripts, usa-os diretamente


- **Exemplos**:

Criar um repositório chamado &lt;repo_name&gt; para o utilizador atual

```sh
x gt repo create <repo_name>
```

Criar um repositório chamado &lt;repo_name&gt; para a organização &lt;org_path&gt;

```sh
x gt repo create <org_path>/<repo_name>
```

- **Utilização**:

```sh
x gt repo create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--access` &lt;private,public&gt; | acesso ao repositório |
| `-p`, `--path` &lt;path&gt; | caminho do repositório |
| `--description` &lt;desc&gt; | descrição do repositório |
| `--homepage` &lt;url&gt; | página inicial do repositório |
| `--gitignore_template` &lt;template_name&gt; | modelo do Git Ignore |
| `--license_template` &lt;license_name&gt; | modelo de licença |
| `--no_issue` | Proibir issues no repositório |
| `--no_wiki` | Proibir o wiki do repositório |
| `--no_comment` | Proibir comentários no repositório |
| `--auto_init` | Inicializar o repositório com README |


### x gt repo edit

Editar a configuração do repositório


- **Exemplos**:

Mudar o repositório x-cmd para um repositório privado

```sh
x gt repo edit --access private user/x-cmd
```

Mudar o nome do repositório "x-cmd" para "myrepo"

```sh
x gt repo edit --name myrepo user/x-cmd
```

Mudar o ramo predefinido do repositório x-cmd para 'main' e desativar a criação de issues

```sh
x gt repo edit --default_branch main --no_issues user/x-cmd
```

- **Utilização**:

```sh
x gt repo edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--name` &lt;rename&gt; | Renomear repositório |
| `--access` &lt;private,public&gt; | Acesso ao repositório |
| `-p`, `--path` &lt;path&gt; | Caminho do repositório |
| `--description` &lt;desc&gt; | Descrição do repositório |
| `--homepage` &lt;url&gt; | Página inicial do repositório |
| `--default_branch` &lt;branch_name&gt; | Branch predefinido do repositório |
| `--default_merge_method` &lt;way&gt; | Método predefinido de fusão de PR do repositório |
| `--no_issue` | Proibir issues do repositório |
| `--no_wiki` | Proibir wiki do repositório |
| `--no_comment` | Proibir comentários no repositório |
| `--no_security_hole` | Proibir acesso público às issues do repositório |
| `--no_pull_requests` | Proibir pull requests do repositório |
| `--no_online_edit` | Proibir edição online do repositório |
| `--no_lightweight_pr` | Proibir pull requests leves do repositório |
| `--yes`, `-y` | Ignorar a confirmação de acesso privado na linha de comandos |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt repo rename

Renomear repositório


- **Utilização**:

```sh
x gt repo rename [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Renomear repositório |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |
| `--yes`, `-y` | Ignorar a confirmação de mudança de nome |


### x gt repo info

Mostrar informação detalhada do repositório


- **Utilização**:

```sh
x gt repo info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo rm

Remover repositório


- **Utilização**:

```sh
x gt repo rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yes`, `-y` | Ignorar a confirmação de remoção |


### x gt repo clear

Limpar repositório


- **Utilização**:

```sh
x gt repo clear [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yes`, `-y` | Ignorar a confirmação de remoção |


### x gt repo cl

Clonar repositório do Gitee


- **Utilização**:

```sh
x gt repo cl|clone <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `#2` | diretório |


### x gt repo fork

Bifurcar repositório do Gitee


- **Exemplos**:

Bifurcar o repositório &lt;owner/repo&gt; para os repositórios do utilizador atual

```sh
x gt repo fork <owner/repo>
```

- **Utilização**:

```sh
x gt repo fork [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Repositório de destino &lt;ownerPath&gt;/&lt;RepoPath&gt; |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Bifurcar para uma organização |
| `-p`, `--path` &lt;path&gt; | caminho do repositório bifurcado (por omissão, o caminho do repositório de origem) |
| `--name` &lt;name&gt; | nome do repositório bifurcado (por omissão, o nome do repositório de origem) |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo apply

Gerir o repositório por configuração declarativa


- **Exemplos**:

Usar repo.yml para gerir o repositório por configuração declarativa

```sh
x gt repo apply ./repo.yml
```

Usar repo.yml para gerir o repositório por configuração declarativa e atribuir ao utilizador 'bot' da configuração o alias 'x-cmd-bot'

```sh
x gt repo apply ./repo.yml bot=x-cmd-bot
```

Usar dados de configuração declarativa pela stdin para gerir o repositório

```sh
cat ./repo.yml | x gt repo apply -
```

- **Utilização**:

```sh
x gt repo apply <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do ficheiro de declaração (yml, json), stdin '-' |
| `#n` | lista de nomes de alias |
