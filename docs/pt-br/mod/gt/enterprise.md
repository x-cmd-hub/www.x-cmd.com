---
url: /pt-br/mod/gt/enterprise.md
---
# x gt enterprise

Gerenciamento de empresas

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gt enterprise ls](#x-gt-enterprise-ls) | Listar todas as empresas |
| [x gt enterprise info](#x-gt-enterprise-info) | Mostrar informações detalhadas da empresa |
| [x gt enterprise repo](#x-gt-enterprise-repo) | Gestão de repositórios da empresa |
| [x gt enterprise member](#x-gt-enterprise-member) | Gestão de membros da empresa |
| [x gt enterprise issue](#x-gt-enterprise-issue) | Gestão de issues da empresa |


### x gt enterprise ls

Listar todas as empresas


- **Uso**:

```sh
x gt enterprise|ent ls
```

### x gt enterprise info

Mostrar informações detalhadas da empresa


- **Uso**:

```sh
x gt enterprise|ent info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço do espaço da empresa |


### x gt enterprise repo

Gestão de repositórios da empresa


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt enterprise repo ls](#x-gt-enterprise-repo-ls) | Listar repositórios da empresa |
| [x gt enterprise repo ll](#x-gt-enterprise-repo-ll) | Exibir repositórios da empresa em uma interface interativa |
| [x gt enterprise repo create](#x-gt-enterprise-repo-create) | Criar repositório da empresa |


### x gt enterprise repo ls

Listar repositórios da empresa


- **Uso**:

```sh
x gt enterprise|ent repo ls [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço do espaço da empresa |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--type` &lt;all,public,internal,private&gt; | Filtrar por tipo de repositório |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--direct` | Obter apenas repositórios diretos |
| `--json`, `-j` | Saída de dados JSON brutos |
| `--csv` | Saída de dados CSV |
| `--yml` | Saída de dados YML |


### x gt enterprise repo ll

Exibir repositórios da empresa em uma interface interativa


- **Uso**:

```sh
x gt enterprise|ent repo ll [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço do espaço da empresa |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo_type` &lt;all&#124;public&#124;internal&#124;private&gt; | Tipo |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--direct` | Obter apenas repositórios diretos |
| `--json`, `-j` | Saída de dados JSON brutos |
| `--csv` | Saída de dados CSV |
| `--yml` | Saída de dados YML |


### x gt enterprise repo create

Criar repositório da empresa


- **Exemplo**:

Criar o repositório &lt;repo_name&gt; na empresa &lt;enterprise&gt;

```sh
x gt enterprise repo create <enterprise>/<repo_name>
```

Criar o repositório &lt;repo_name&gt; na empresa &lt;enterprise&gt;

```sh
x gt enterprise repo create --enterprise <enterprise> <repo_name>
```

- **Uso**:

```sh
x gt enterprise|ent repo create [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--enterprise`, `-e` &lt;enterprise_address&gt; | Endereço do espaço da empresa |
| `-p`, `--path` &lt;repo_path&gt; | Caminho do repositório |
| `--access` &lt;private,public,innerSource&gt; | Acesso ao repositório |
| `--description` &lt;desc&gt; | Descrição |
| `--homepage` &lt;url&gt; | Página inicial |
| `--gitignore_template` &lt;template_name&gt; | Modelo do Git Ignore |
| `--license_template` &lt;license_name&gt; | Modelo de licença |
| `--project_creator` &lt;username&gt; | Gerente do repositório |
| `--members` &lt;login or email(separator ,)&gt; | Membros(usuário ou e-mail) |
| `--no_issue` | Desabilitar issues do repositório |
| `--no_wiki` | Desabilitar wiki do repositório |
| `--no_comment` | Desabilitar comentários do repositório |
| `--auto_init` | Inicializar o repositório com README |
| `--outsourced` | Marcar o repositório como terceirizado |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt enterprise member

Gestão de membros da empresa


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt enterprise member ls](#x-gt-enterprise-member-ls) | Exibir repositórios de membros da empresa em uma interface interativa |
| [x gt enterprise member ll](#x-gt-enterprise-member-ll) | Listar membros da empresa |
| [x gt enterprise member add](#x-gt-enterprise-member-add) | Adicionar membro da empresa |
| [x gt enterprise member edit](#x-gt-enterprise-member-edit) | Editar informações do membro da empresa |
| [x gt enterprise member info](#x-gt-enterprise-member-info) | Exibir informações do usuário membro |
| [x gt enterprise member rm](#x-gt-enterprise-member-rm) | Remover membro |


### x gt enterprise member ls

Exibir repositórios de membros da empresa em uma interface interativa


- **Uso**:

```sh
x gt enterprise|ent member ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Endereço do espaço da empresa |
| `--role` &lt;all&#124;member&#124;admin&gt; | Filtrar por tipo de função |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON brutos |
| `--csv` | Saída de dados CSV |
| `--yml` | Saída de dados YML |


### x gt enterprise member ll

Listar membros da empresa


- **Uso**:

```sh
x gt enterprise|ent member ll [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Endereço do espaço da empresa |
| `--role` &lt;all&#124;member&#124;admin&gt; | Filtrar por tipo de função |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON brutos |
| `--csv` | Saída de dados CSV |
| `--yml` | Saída de dados YML |


### x gt enterprise member add

Adicionar membro da empresa


- **Uso**:

```sh
x gt enterprise|ent member add [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço de login do usuário |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Endereço do espaço da empresa |
| `--role` &lt;member&#124;admin&#124;outsourced&gt; | Função do membro |
| `--email` &lt;email&gt; | E-mail do membro |
| `--name` &lt;mark_name&gt; | Nome real do membro(nome de nota) |


### x gt enterprise member edit

Editar informações do membro da empresa


- **Uso**:

```sh
x gt enterprise|ent member edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço de login do usuário |


### x gt enterprise member info

Exibir informações do usuário membro


- **Uso**:

```sh
x gt enterprise|ent member info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço de login do usuário |


### x gt enterprise member rm

Remover membro


- **Uso**:

```sh
x gt enterprise|ent member rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço de login do usuário |


### x gt enterprise issue

Gestão de issues da empresa


- **Exemplo**:

Listar todas as issues abertas atribuídas a &lt;username&gt; na empresa &lt;enterprise&gt;

```sh
x gt enterprise issue ls --enterprise <enterprise> --assignee <username>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt enterprise issue ls](#x-gt-enterprise-issue-ls) | Listar issues da empresa |
| [x gt enterprise issue info](#x-gt-enterprise-issue-info) | Obter informações da issue da empresa |


### x gt enterprise issue ls

Listar issues da empresa


- **Uso**:

```sh
x gt enterprise|ent issue ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Endereço do espaço da empresa |
| `--direction` &lt;asc,desc&gt; | Direção de ordenação |
| `--sort` &lt;created,updated&gt; | Método de ordenação |
| `--state` &lt;open,progressing,closed,rejected&gt; | Estado da issue |
| `--labels` &lt;label(separator ,)&gt; | Filtro de labels |
| `--milestone` &lt;id&gt; | ID do marco |
| `--assignee` &lt;username&gt; | Responsável |
| `--creator` &lt;username&gt; | Criador |
| `--program` &lt;project_name&gt; | Nome do programa |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt enterprise issue info

Obter informações da issue da empresa


- **Uso**:

```sh
x gt enterprise|ent issue info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número da issue(diferencia maiúsculas. Sem #) |
