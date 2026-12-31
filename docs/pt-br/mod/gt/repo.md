---
url: /pt-br/mod/gt/repo.md
---
# x gt repo

Gerenciamento de repositórios

## Exemplo

Saída dos repositórios do usuário atual como lista

```sh
x gt repo ll
```

Interface interativa para mostrar os repositórios do usuário atual

```sh
x gt repo ls
```

## Subcomando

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
| [x gt repo apply](#x-gt-repo-apply) | Gerenciar o repositório por configuração declarativa |
| [x gt repo collaborator](/pt-br/mod/gt/repo-collaborator.md) | gestão de colaboradores do repositório |
| [x gt repo pr](/pt-br/mod/gt/repo-pr.md) | gestão de pull requests do repositório |
| [x gt repo issue](/pt-br/mod/gt/repo-issue.md) | gestão de issues do repositório |
| [x gt repo tag](/pt-br/mod/gt/repo-tag.md) | gestão de etiquetas do repositório |
| [x gt repo push](/pt-br/mod/gt/repo-push.md) | gestão de regras de push do repositório |
| [x gt repo hook](/pt-br/mod/gt/repo-hook.md) | gestão de webhooks do repositório |
| [x gt repo page](/pt-br/mod/gt/repo-page.md) | gestão de páginas do repositório |
| [x gt repo commit](/pt-br/mod/gt/repo-commit.md) | gestão de commits do repositório |
| [x gt repo branch](/pt-br/mod/gt/repo-branch.md) | gestão de ramos do repositório |
| [x gt repo release](/pt-br/mod/gt/repo-release.md) | gestão de versões do repositório |


### x gt repo ls

Interface interativa para mostrar os repositórios por proprietário



`x gt repo ls` é um açúcar de múltiplos comandos para usar com facilidade
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`



Se precisar de mais opções de controle, use-os diretamente


- **Exemplo**:

Interface interativa para mostrar os repositórios do usuário atual

```sh
x gt repo ls
```

Interface interativa para mostrar os repositórios de &lt;org_path&gt;

```sh
x gt repo ls <org_path>
```

- **Uso**:

```sh
x gt repo ls [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (ownerPath padrão: usuário atual) |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |


### x gt repo browse

Abrir o repositório no navegador web



::: tip Pode-se especificar a variável de ambiente `BROWSER` para usar um navegador ao abrir
`BROWSER = "open -a '/Applications/Google Chrome.app'"`
:::


- **Uso**:

```sh
x gt repo browse|b <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


### x gt repo ll

Listar repositórios por proprietário



`x gt repo ls` é um açúcar de múltiplos comandos para usar com facilidade
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`

Se precisar de mais opções de controle ou usar em scripts, use-os diretamente


- **Exemplo**:

Saída dos repositórios do usuário atual como lista

```sh
x gt repo ls
```

Saída dos repositórios de &lt;org_path&gt; como lista

```sh
x gt repo ls <org_path>
```

- **Uso**:

```sh
x gt repo ll [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (ownerPath padrão: usuário atual) |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo create

Criar repositório



`x gt repo create` é um açúcar de múltiplos comandos para usar com facilidade
* `x gt user repo create`
* `x gt org repo create`
* `x gt enterprise repo create`

Se precisar de mais opções de controle ou usar em scripts, use-os diretamente


- **Exemplo**:

Criar um repositório chamado &lt;repo_name&gt; para o usuário atual

```sh
x gt repo create <repo_name>
```

Criar um repositório chamado &lt;repo_name&gt; para a organização &lt;org_path&gt;

```sh
x gt repo create <org_path>/<repo_name>
```

- **Uso**:

```sh
x gt repo create [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


- **Flag**:


| Nome, abreviação | Descrição |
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


- **Exemplo**:

Mudar o repositório x-cmd para um repositório privado

```sh
x gt repo edit --access private user/x-cmd
```

Renomear o repositório "x-cmd" para "myrepo"

```sh
x gt repo edit --name myrepo user/x-cmd
```

Mudar a branch padrão do repositório x-cmd para 'main' e desativar a criação de issues

```sh
x gt repo edit --default_branch main --no_issues user/x-cmd
```

- **Uso**:

```sh
x gt repo edit|ed [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--name` &lt;rename&gt; | Renomear repositório |
| `--access` &lt;private,public&gt; | Acesso ao repositório |
| `-p`, `--path` &lt;path&gt; | Caminho do repositório |
| `--description` &lt;desc&gt; | Descrição do repositório |
| `--homepage` &lt;url&gt; | Página inicial do repositório |
| `--default_branch` &lt;branch_name&gt; | Branch padrão do repositório |
| `--default_merge_method` &lt;way&gt; | Método padrão de merge de PR do repositório |
| `--no_issue` | Proibir issues do repositório |
| `--no_wiki` | Proibir wiki do repositório |
| `--no_comment` | Proibir comentários no repositório |
| `--no_security_hole` | Proibir acesso público às issues do repositório |
| `--no_pull_requests` | Proibir pull requests do repositório |
| `--no_online_edit` | Proibir edição online do repositório |
| `--no_lightweight_pr` | Proibir pull requests leves do repositório |
| `--yes`, `-y` | Ignorar a confirmação de acesso privado na linha de comando |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt repo rename

Renomear repositório


- **Uso**:

```sh
x gt repo rename [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Renomear repositório |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON brutos |
| `--yes`, `-y` | Ignorar a confirmação de renomeação |


### x gt repo info

Mostrar informação detalhada do repositório


- **Uso**:

```sh
x gt repo info [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo rm

Remover repositório


- **Uso**:

```sh
x gt repo rm [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yes`, `-y` | Ignorar a confirmação de remoção |


### x gt repo clear

Limpar repositório


- **Uso**:

```sh
x gt repo clear [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yes`, `-y` | Ignorar a confirmação de remoção |


### x gt repo cl

Clonar repositório do Gitee


- **Uso**:

```sh
x gt repo cl|clone <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `#2` | diretório |


### x gt repo fork

Bifurcar repositório do Gitee


- **Exemplo**:

Fazer fork do repositório &lt;owner/repo&gt; para os repositórios do usuário atual

```sh
x gt repo fork <owner/repo>
```

- **Uso**:

```sh
x gt repo fork [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Repositório de destino &lt;ownerPath&gt;/&lt;RepoPath&gt; |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Bifurcar para uma organização |
| `-p`, `--path` &lt;path&gt; | caminho do repositório bifurcado (por omissão, o caminho do repositório de origem) |
| `--name` &lt;name&gt; | nome do repositório bifurcado (por omissão, o nome do repositório de origem) |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo apply

Gerenciar o repositório por configuração declarativa


- **Exemplo**:

Usar repo.yml para gerenciar o repositório por configuração declarativa

```sh
x gt repo apply ./repo.yml
```

Usar repo.yml para gerenciar o repositório por configuração declarativa e atribuir ao usuário 'bot' da configuração o alias 'x-cmd-bot'

```sh
x gt repo apply ./repo.yml bot=x-cmd-bot
```

Usar dados de configuração declarativa pela stdin para gerenciar o repositório

```sh
cat ./repo.yml | x gt repo apply -
```

- **Uso**:

```sh
x gt repo apply <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do arquivo de declaração (yml, json), stdin '-' |
| `#n` | lista de nomes de alias |
