---
url: /pt-br/mod/gt/user.md
---
# x gt user

Gerenciamento de usuários

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gt user info](#x-gt-user-info) | Mostrar informações do usuário |
| [x gt user email](#x-gt-user-email) | Listar e-mails do usuário atual |
| [x gt user issue](#x-gt-user-issue) | Listar issues do usuário |
| [x gt user ssh](#x-gt-user-ssh) | Gerenciamento de chaves públicas do usuário |
| [x gt user repo](#x-gt-user-repo) | Gerenciamento de repositórios do usuário |


### x gt user info

Mostrar informações do usuário


- **Exemplo**:

Mostrar informações do usuário atual

```sh
x gt user info
```

Mostrar informações do usuário &lt;username&gt;

```sh
x gt user info <username>
```

- **Uso**:

```sh
x gt user info [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Login do usuário |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt user email

Listar e-mails do usuário atual


- **Uso**:

```sh
x gt user email [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt user issue

Listar issues do usuário


- **Uso**:

```sh
x gt user issue [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--filter` &lt;assigned,created,all&gt; | Filtro de issues |
| `--state` &lt;state&gt; | Estado da issue |
| `--direction` &lt;desc,asc&gt; | Direção de ordenação |
| `--labels` &lt;labels(separator ,)&gt; | Filtrar por rótulos |
| `--since` &lt;ISO 8601&gt; | Hora de início da atualização |
| `--schedule` &lt;ISO 8601&gt; | Data de início planejada |
| `--deadline` &lt;ISO 8601&gt; | Data de vencimento planejada |
| `--created_at` &lt;ISO 8601&gt; | Hora de criação da issue |
| `--finished_at` &lt;ISO 8601&gt; | Hora de conclusão da issue |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt user ssh

Gerenciamento de chaves públicas do usuário


- **Exemplo**:

Listar a chave pública SSH do usuário atual

```sh
x gt user ssh ls
```

Usar stdin para passar a chave pública e criar a chave SSH pública

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt user ssh ls](#x-gt-user-ssh-ls) | Listar as chaves públicas SSH do usuário |
| [x gt user ssh create](#x-gt-user-ssh-create) | Criar uma chave pública SSH para o usuário |
| [x gt user ssh info](#x-gt-user-ssh-info) | Saída das informações de uma chave pública SSH |
| [x gt user ssh rm](#x-gt-user-ssh-rm) | Remover uma chave pública SSH do usuário |


### x gt user ssh ls

Listar as chaves públicas SSH do usuário


- **Uso**:

```sh
x gt user ssh ls [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o nome de usuário. por padrão é o usuário atual |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON brutos |
| `--csv` | Saída de dados csv |
| `--yml` | Saída de dados yml |


### x gt user ssh create

Criar uma chave pública SSH para o usuário


- **Exemplo**:

Criar uma chave pública SSH e o título da chave é &lt;title&gt;

```sh
x gt user ssh create --title <title> "ssh-rsa ..."
```

Usar stdin para passar a chave pública SSH e criá-la

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Uso**:

```sh
x gt user ssh create [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave pública SSH, stdin '-' |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--title` &lt;title&gt; | Um nome descritivo para a nova chave. por padrão é o prefixo da chave |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt user ssh info

Saída das informações de uma chave pública SSH


- **Uso**:

```sh
x gt user ssh info [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave pública (obtido com `x gt user ssh ls`) |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt user ssh rm

Remover uma chave pública SSH do usuário


- **Uso**:

```sh
x gt user ssh rm [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave pública (obtido com `x gt user ssh ls`) |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yes`, `-y` | Ignorar a confirmação de remoção |


### x gt user repo

Gerenciamento de repositórios do usuário


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt user repo ll](#x-gt-user-repo-ll) | Listar repositórios do usuário |
| [x gt user repo ls](#x-gt-user-repo-ls) | UI interativa para mostrar os repositórios do usuário |
| [x gt user repo create](#x-gt-user-repo-create) | Criar um repositório para o usuário atual |


### x gt user repo ll

Listar repositórios do usuário


- **Exemplo**:

Listar os repositórios do usuário atual

```sh
x gt user repo ls
```

Listar os repositórios do usuário &lt;username&gt;

```sh
x gt user repo ls <username>
```

- **Uso**:

```sh
x gt user repo ll [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Login do usuário |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | Filtrar por tipo de repositório |
| `--affiliation` &lt;owner,organization_member...&gt; | Filtrar por afiliação do repositório |
| `--direction` &lt;direction_way&gt; | Direção de ordenação |
| `--sort` &lt;sort_way&gt; | Método de ordenação |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON brutos |
| `--csv` | Saída de dados csv |
| `--yml` | Saída de dados yml |


### x gt user repo ls

UI interativa para mostrar os repositórios do usuário


- **Exemplo**:

UI interativa para mostrar os repositórios do usuário atual

```sh
x gt user repo ls
```

UI interativa para mostrar os repositórios do usuário &lt;username&gt;

```sh
x gt user repo ls <username>
```

- **Uso**:

```sh
x gt user repo ls [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Login do usuário |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | Filtrar por tipo de repositório |
| `--affiliation` &lt;owner,organization_member...&gt; | Filtrar por afiliação do repositório |
| `--direction` &lt;direction_way&gt; | Direção de ordenação |
| `--sort` &lt;sort_way&gt; | Método de ordenação |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |


### x gt user repo create

Criar um repositório para o usuário atual


- **Uso**:

```sh
x gt user repo create [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--access` &lt;private,public&gt; | Acesso ao repositório |
| `-p`, `--path` &lt;path&gt; | Caminho do repositório |
| `--description` &lt;desc&gt; | Descrição do repositório |
| `--homepage` &lt;url&gt; | Página inicial do repositório |
| `--gitignore_template` &lt;template_name&gt; | Modelo do Git Ignore |
| `--license_template` &lt;license_name&gt; | Modelo de licença |
| `--no_issue` | Desabilitar issues do repositório |
| `--no_wiki` | Desabilitar wiki do repositório |
| `--no_comment` | Desabilitar comentários do repositório |
| `--auto_init` | Inicializar o repositório com README |
| `--json`, `-j` | Saída de dados JSON brutos |
