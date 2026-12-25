---
url: /pt-pt/mod/gt/user.md
---
# x gt user

Gestão de utilizadores

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt user info](#x-gt-user-info) | Mostrar informações do utilizador |
| [x gt user email](#x-gt-user-email) | Listar e-mails do utilizador atual |
| [x gt user issue](#x-gt-user-issue) | Listar issues do utilizador |
| [x gt user ssh](#x-gt-user-ssh) | Gestão de chaves públicas do utilizador |
| [x gt user repo](#x-gt-user-repo) | Gestão de repositórios do utilizador |


### x gt user info

Mostrar informações do utilizador


- **Exemplos**:

Mostrar informações do utilizador atual

```sh
x gt user info
```

Mostrar informações do utilizador &lt;username&gt;

```sh
x gt user info <username>
```

- **Utilização**:

```sh
x gt user info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Início de sessão do utilizador |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt user email

Listar e-mails do utilizador atual


- **Utilização**:

```sh
x gt user email [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt user issue

Listar issues do utilizador


- **Utilização**:

```sh
x gt user issue [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--filter` &lt;assigned,created,all&gt; | Filtro de issues |
| `--state` &lt;state&gt; | Estado da issue |
| `--direction` &lt;desc,asc&gt; | Direção de ordenação |
| `--labels` &lt;labels(separator ,)&gt; | Filtrar por rótulos |
| `--since` &lt;ISO 8601&gt; | Hora de início da atualização |
| `--schedule` &lt;ISO 8601&gt; | Data de início planeada |
| `--deadline` &lt;ISO 8601&gt; | Data de vencimento planeada |
| `--created_at` &lt;ISO 8601&gt; | Hora de criação da issue |
| `--finished_at` &lt;ISO 8601&gt; | Hora de conclusão da issue |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt user ssh

Gestão de chaves públicas do utilizador


- **Exemplos**:

Listar a chave pública SSH do utilizador atual

```sh
x gt user ssh ls
```

Usar stdin para passar a chave pública e criar a chave pública SSH

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt user ssh ls](#x-gt-user-ssh-ls) | Listar as chaves públicas SSH do utilizador |
| [x gt user ssh create](#x-gt-user-ssh-create) | Criar uma chave pública SSH para o utilizador |
| [x gt user ssh info](#x-gt-user-ssh-info) | Saída das informações de uma chave pública SSH |
| [x gt user ssh rm](#x-gt-user-ssh-rm) | Remover uma chave pública SSH do utilizador |


### x gt user ssh ls

Listar as chaves públicas SSH do utilizador


- **Utilização**:

```sh
x gt user ssh ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o nome de utilizador. por predefinição é o utilizador atual |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON em bruto |
| `--csv` | Saída de dados csv |
| `--yml` | Saída de dados yml |


### x gt user ssh create

Criar uma chave pública SSH para o utilizador


- **Exemplos**:

Criar uma chave pública SSH em que o título da chave é &lt;title&gt;

```sh
x gt user ssh create --title <title> "ssh-rsa ..."
```

Usar stdin para passar a chave pública SSH e criá-la

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Utilização**:

```sh
x gt user ssh create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave pública SSH, stdin '-' |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--title` &lt;title&gt; | Um nome descritivo para a nova chave. por predefinição é o prefixo da chave |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt user ssh info

Saída das informações de uma chave pública SSH


- **Utilização**:

```sh
x gt user ssh info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave pública (obtido com `x gt user ssh ls`) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt user ssh rm

Remover uma chave pública SSH do utilizador


- **Utilização**:

```sh
x gt user ssh rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave pública (obtido com `x gt user ssh ls`) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yes`, `-y` | Ignorar a confirmação de remoção |


### x gt user repo

Gestão de repositórios do utilizador


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt user repo ll](#x-gt-user-repo-ll) | Listar repositórios do utilizador |
| [x gt user repo ls](#x-gt-user-repo-ls) | UI interativa para mostrar os repositórios do utilizador |
| [x gt user repo create](#x-gt-user-repo-create) | Criar um repositório para o utilizador atual |


### x gt user repo ll

Listar repositórios do utilizador


- **Exemplos**:

Listar os repositórios do utilizador atual

```sh
x gt user repo ls
```

Listar os repositórios do utilizador &lt;username&gt;

```sh
x gt user repo ls <username>
```

- **Utilização**:

```sh
x gt user repo ll [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Início de sessão do utilizador |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | Filtrar por tipo de repositório |
| `--affiliation` &lt;owner,organization_member...&gt; | Filtrar por afiliação do repositório |
| `--direction` &lt;direction_way&gt; | Direção de ordenação |
| `--sort` &lt;sort_way&gt; | Método de ordenação |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON em bruto |
| `--csv` | Saída de dados csv |
| `--yml` | Saída de dados yml |


### x gt user repo ls

UI interativa para mostrar os repositórios do utilizador


- **Exemplos**:

UI interativa para mostrar os repositórios do utilizador atual

```sh
x gt user repo ls
```

UI interativa para mostrar os repositórios do utilizador &lt;username&gt;

```sh
x gt user repo ls <username>
```

- **Utilização**:

```sh
x gt user repo ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Início de sessão do utilizador |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | Filtrar por tipo de repositório |
| `--affiliation` &lt;owner,organization_member...&gt; | Filtrar por afiliação do repositório |
| `--direction` &lt;direction_way&gt; | Direção de ordenação |
| `--sort` &lt;sort_way&gt; | Método de ordenação |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |


### x gt user repo create

Criar um repositório para o utilizador atual


- **Utilização**:

```sh
x gt user repo create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--access` &lt;private,public&gt; | Acesso ao repositório |
| `-p`, `--path` &lt;path&gt; | Caminho do repositório |
| `--description` &lt;desc&gt; | Descrição do repositório |
| `--homepage` &lt;url&gt; | Página inicial do repositório |
| `--gitignore_template` &lt;template_name&gt; | Modelo do Git Ignore |
| `--license_template` &lt;license_name&gt; | Modelo de licença |
| `--no_issue` | Desativar issues do repositório |
| `--no_wiki` | Desativar a wiki do repositório |
| `--no_comment` | Desativar comentários do repositório |
| `--auto_init` | Inicializar o repositório com README |
| `--json`, `-j` | Saída de dados JSON em bruto |
