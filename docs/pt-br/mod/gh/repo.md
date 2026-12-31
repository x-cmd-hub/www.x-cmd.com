---
url: /pt-br/mod/gh/repo.md
---
# x gh repo

gerenciamento de repositórios

## Exemplo

Mostra como lista os repositórios do usuário atual

```sh
x gh repo ls
```

IU interativa mostra os repositórios do usuário atual

```sh
x gh repo app
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh repo ls](#x-gh-repo-ls) | IU interativa mostra os repositórios por proprietário |
| [x gh repo ll](#x-gh-repo-ll) | Listar repositórios por proprietário |
| [x gh repo info](#x-gh-repo-info) | Mostrar a informação detalhada do repositório |
| [x gh repo create](#x-gh-repo-create) | Criar repositório |
| [x gh repo edit](#x-gh-repo-edit) | Editar a configuração do repositório |
| [x gh repo rename](#x-gh-repo-rename) | Mudar o nome do repositório |
| [x gh repo rm](#x-gh-repo-rm) | Remover repositório |
| [x gh repo browse](#x-gh-repo-browse) | Abrir o repositório no navegador web |
| [x gh repo cl](#x-gh-repo-cl) | Clonar o repositório do GitHub |
| [x gh repo fork](#x-gh-repo-fork) | Biforcar o repositório do GitHub |
| [x gh repo download](#x-gh-repo-download) | Transferir o arquivo do repositório do GitHub |
| [x gh repo apply](#x-gh-repo-apply) | Gerenciar o repositório por configuração declarativa |
| [x gh repo team](#x-gh-repo-team) | Listar as equipes do repositório |
| [x gh repo collaborator](/pt-br/mod/gh/repo-collaborator.md) | gestão de colaboradores do repositório |
| [x gh repo file](/pt-br/mod/gh/repo-file.md) | gestão de colaboradores do repositório |
| [x gh repo pr](/pt-br/mod/gh/repo-pr.md) | gestão de pull requests do repositório |
| [x gh repo hook](/pt-br/mod/gh/repo-hook.md) | gestão de webhooks do repositório |
| [x gh repo branch](/pt-br/mod/gh/repo-branch.md) | gestão de branches do repositório |
| [x gh repo tag](/pt-br/mod/gh/repo-tag.md) | gestão de tags do repositório |
| [x gh repo release](/pt-br/mod/gh/repo-release.md) | gestão de versões do repositório |
| [x gh repo label](/pt-br/mod/gh/repo-label.md) | gestão de etiquetas de issues do repositório |
| [x gh repo topic](/pt-br/mod/gh/repo-topic.md) | gestão de tópicos do repositório |


### x gh repo ls

IU interativa mostra os repositórios por proprietário



`x gh repo ls` é um comando combinado de múltiplos comandos para usar convenientemente
* `x gh user repo ls`
* `x gh org repo ls`



Se precisar de mais opções de controle, use-os


- **Exemplo**:

IU interativa mostra os repositórios do usuário atual

```sh
x gh repo ls
```

IU interativa mostra os repositórios de &lt;org_path&gt;

```sh
x gh repo ls <org_path>
```

Listar todos os repositórios públicos atuais com IU interativa

```sh
x gh repo ls --type public
```

Listar todos os repositórios públicos atuais ordenados por data de criação com IU interativa

```sh
x gh repo ls --type public --sort created
```

- **Uso**:

```sh
x gh repo ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do proprietário |


### x gh repo ll

Listar repositórios por proprietário



`x gh repo ll` é um comando combinado de múltiplos comandos para usar convenientemente
* `x gh user repo ll`
* `x gh org repo ll`

Se precisar de mais opções de controle ou usá-lo em scripts, use-os


- **Exemplo**:

Mostra como lista os repositórios do usuário atual

```sh
x gh repo ll
```

Mostra como lista os repositórios de &lt;org_path&gt;

```sh
x gh repo ll <org_path>
```

Listar todos os repositórios públicos atuais com tabela de terminal

```sh
x gh repo ll --type public
```

Listar todos os repositórios públicos atuais ordenados por data de criação com tabela de terminal

```sh
x gh repo ll --type public --sort created
```

- **Uso**:

```sh
x gh repo ll <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do proprietário |


### x gh repo info

Mostrar a informação detalhada do repositório


- **Exemplo**:

Ver as informações sobre o repositório x-cmd

```sh
x gh repo info x-cmd/x-cmd
```

- **Uso**:

```sh
x gh repo info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo create

Criar repositório



`x gh repo create` é um comando combinado de múltiplos comandos para usar convenientemente
* `x gh user repo create`
* `x gh org repo create`

Se precisar de mais opções de controle ou usá-lo em scripts, use-os


- **Exemplo**:

Criar um repositório público chamado x-cmd

```sh
x gh repo create --access public x-cmd
```

Criar um repositório GitHub chamado "x-cmd" com licença BSD-2-Clause e descrição "it is my repo"

```sh
x gh repo create --license_template BSD-2-Clause --description "it is my repo" x-cmd
```

- **Uso**:

```sh
x gh repo create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo edit

Editar a configuração do repositório


- **Exemplo**:

Mudar o repositório x-cmd para um repositório privado

```sh
x gh repo edit --access private user/x-cmd
```

Mudar o nome do repositório "x-cmd" para "myrepo"

```sh
x gh repo edit --name myrepo user/x-cmd
```

Mudar o branch padrão do repositório x-cmd para 'main' e desativar a criação de issues

```sh
x gh repo edit --default_branch main --no_issues user/x-cmd
```

- **Uso**:

```sh
x gh repo edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | '&lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt;' |


### x gh repo rename

Mudar o nome do repositório


- **Exemplo**:

mudar o nome do repositório &lt;owner&gt;/&lt;old_name&gt; =&gt; &lt;new_name&gt;

```sh
x gh repo rename -r <owner>/<old_name> <new_name>
```

- **Uso**:

```sh
x gh repo rename <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Mudar o nome do repositório |


### x gh repo rm

Remover repositório


- **Exemplo**:

Remover o repositório &lt;owner&gt;/&lt;repo&gt;

```sh
x gh repo rm <owner>/<repo>
```

- **Uso**:

```sh
x gh repo rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo browse

Abrir o repositório no navegador web


- **Uso**:

```sh
x gh repo browse|b <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo cl

Clonar o repositório do GitHub


- **Uso**:

```sh
x gh repo cl|clone <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `#2` | diretório |


### x gh repo fork

Biforcar o repositório do GitHub


- **Exemplo**:

Fazer fork do repositório &lt;owner/repo&gt; para os repositórios do usuário atual

```sh
x gh repo fork <owner/repo>
```

- **Uso**:

```sh
x gh repo fork <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Repositório de destino &lt;ownerPath&gt;/&lt;RepoPath&gt; |


### x gh repo download

Transferir o arquivo do repositório do GitHub


- **Exemplo**:

Transferir o arquivo tarball do branch padrão do repositório &lt;owner&gt;/&lt;repo&gt; para o diretório atual

```sh
x gh repo download <owner>/<repo>
```

Transferir o arquivo zipball da ref especificada &lt;commit SHA&#124;branch&#124;tag&gt; do repositório &lt;owner&gt;/&lt;repo&gt; para o diretório atual

```sh
x gh repo download <owner>/<repo>@<git_ref> ./<repo>.zip
```

Baixar o repositório &lt;owner&gt;/&lt;repo&gt; e descompactar os arquivos do pacote no caminho de diretório &lt;dir&gt;

```sh
x gh repo download <owner>/<repo> ./<dir>
```

- **Uso**:

```sh
x gh repo download <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;RepoPath&gt; (branch padrão) ou &lt;ownerPath&gt;/&lt;RepoPath&gt;@&lt;ref&gt; |
| `#2` | caminho do arquivo compactado .tar.gz ou .zip, ou descompactar o arquivo em um caminho de diretório |


### x gh repo apply

Gerenciar o repositório por configuração declarativa


- **Exemplo**:

Usar a configuração declarativa repo.yml para gerenciar o repositório

```sh
x gh repo apply ./repo.yml
```

Usar a configuração declarativa repo.yml para gerenciar o repositório e substituir o apelido do usuário 'bot' por 'x-cmd-bot'

```sh
x gh repo apply ./repo.yml bot=x-cmd-bot
```

Usar os dados de configuração da entrada padrão para gerenciar o repositório de forma declarativa

```sh
cat ./repo.yml | x gh repo apply -
```

- **Uso**:

```sh
x gh repo apply <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do arquivo de declaração (yml, json), stdin '-' |
| `#n` | lista de substituição de apelidos |


### x gh repo team

Listar as equipes do repositório


- **Uso**:

```sh
x gh repo team
```