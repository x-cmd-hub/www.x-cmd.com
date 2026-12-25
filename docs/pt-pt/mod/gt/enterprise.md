---
url: /pt-pt/mod/gt/enterprise.md
---
# x gt enterprise

Gestão de empresas

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt enterprise ls](#x-gt-enterprise-ls) | Listar todas as empresas |
| [x gt enterprise info](#x-gt-enterprise-info) | Mostrar informações detalhadas da empresa |
| [x gt enterprise repo](#x-gt-enterprise-repo) | Gestão de repositórios da empresa |
| [x gt enterprise member](#x-gt-enterprise-member) | Gestão de membros da empresa |
| [x gt enterprise issue](#x-gt-enterprise-issue) | Gestão de issues da empresa |


### x gt enterprise ls

Listar todas as empresas


- **Utilização**:

```sh
x gt enterprise|ent ls
```

### x gt enterprise info

Mostrar informações detalhadas da empresa


- **Utilização**:

```sh
x gt enterprise|ent info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço do espaço da empresa |


### x gt enterprise repo

Gestão de repositórios da empresa


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt enterprise repo ls](#x-gt-enterprise-repo-ls) | Listar repositórios da empresa |
| [x gt enterprise repo ll](#x-gt-enterprise-repo-ll) | Apresentar os repositórios da empresa numa interface interativa |
| [x gt enterprise repo create](#x-gt-enterprise-repo-create) | Criar repositório da empresa |


### x gt enterprise repo ls

Listar repositórios da empresa


- **Utilização**:

```sh
x gt enterprise|ent repo ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço do espaço da empresa |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--type` &lt;all,public,internal,private&gt; | Filtrar por tipo de repositório |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--direct` | Obter apenas repositórios diretos |
| `--json`, `-j` | Saída de dados JSON em bruto |
| `--csv` | Saída de dados CSV |
| `--yml` | Saída de dados YML |


### x gt enterprise repo ll

Apresentar os repositórios da empresa numa interface interativa


- **Utilização**:

```sh
x gt enterprise|ent repo ll [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço do espaço da empresa |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo_type` &lt;all&#124;public&#124;internal&#124;private&gt; | Tipo |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--direct` | Obter apenas repositórios diretos |
| `--json`, `-j` | Saída de dados JSON em bruto |
| `--csv` | Saída de dados CSV |
| `--yml` | Saída de dados YML |


### x gt enterprise repo create

Criar repositório da empresa


- **Exemplos**:

Criar o repositório &lt;repo_name&gt; na empresa &lt;enterprise&gt;

```sh
x gt enterprise repo create <enterprise>/<repo_name>
```

Criar o repositório &lt;repo_name&gt; na empresa &lt;enterprise&gt;

```sh
x gt enterprise repo create --enterprise <enterprise> <repo_name>
```

- **Utilização**:

```sh
x gt enterprise|ent repo create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--enterprise`, `-e` &lt;enterprise_address&gt; | Endereço do espaço da empresa |
| `-p`, `--path` &lt;repo_path&gt; | Caminho do repositório |
| `--access` &lt;private,public,innerSource&gt; | Acesso ao repositório |
| `--description` &lt;desc&gt; | Descrição |
| `--homepage` &lt;url&gt; | Página inicial |
| `--gitignore_template` &lt;template_name&gt; | Modelo do Git Ignore |
| `--license_template` &lt;license_name&gt; | Modelo de licença |
| `--project_creator` &lt;username&gt; | Gestor do repositório |
| `--members` &lt;login or email(separator ,)&gt; | Membros (utilizador ou e-mail) |
| `--no_issue` | Desativar issues do repositório |
| `--no_wiki` | Desativar a wiki do repositório |
| `--no_comment` | Desativar comentários do repositório |
| `--auto_init` | Inicializar o repositório com README |
| `--outsourced` | Marcar o repositório como subcontratado |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt enterprise member

Gestão de membros da empresa


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt enterprise member ls](#x-gt-enterprise-member-ls) | Apresentar os repositórios de membros da empresa numa interface interativa |
| [x gt enterprise member ll](#x-gt-enterprise-member-ll) | Listar membros da empresa |
| [x gt enterprise member add](#x-gt-enterprise-member-add) | Adicionar membro da empresa |
| [x gt enterprise member edit](#x-gt-enterprise-member-edit) | Editar informações do membro da empresa |
| [x gt enterprise member info](#x-gt-enterprise-member-info) | Apresentar informações do utilizador membro |
| [x gt enterprise member rm](#x-gt-enterprise-member-rm) | Remover membro |


### x gt enterprise member ls

Apresentar os repositórios de membros da empresa numa interface interativa


- **Utilização**:

```sh
x gt enterprise|ent member ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Endereço do espaço da empresa |
| `--role` &lt;all&#124;member&#124;admin&gt; | Filtrar por tipo de função |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON em bruto |
| `--csv` | Saída de dados CSV |
| `--yml` | Saída de dados YML |


### x gt enterprise member ll

Listar membros da empresa


- **Utilização**:

```sh
x gt enterprise|ent member ll [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Endereço do espaço da empresa |
| `--role` &lt;all&#124;member&#124;admin&gt; | Filtrar por tipo de função |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON em bruto |
| `--csv` | Saída de dados CSV |
| `--yml` | Saída de dados YML |


### x gt enterprise member add

Adicionar membro da empresa


- **Utilização**:

```sh
x gt enterprise|ent member add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço de início de sessão do utilizador |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Endereço do espaço da empresa |
| `--role` &lt;member&#124;admin&#124;outsourced&gt; | Função do membro |
| `--email` &lt;email&gt; | E-mail do membro |
| `--name` &lt;mark_name&gt; | Nome real do membro (nome de nota) |


### x gt enterprise member edit

Editar informações do membro da empresa


- **Utilização**:

```sh
x gt enterprise|ent member edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço de início de sessão do utilizador |


### x gt enterprise member info

Apresentar informações do utilizador membro


- **Utilização**:

```sh
x gt enterprise|ent member info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço de início de sessão do utilizador |


### x gt enterprise member rm

Remover membro


- **Utilização**:

```sh
x gt enterprise|ent member rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço de início de sessão do utilizador |


### x gt enterprise issue

Gestão de issues da empresa


- **Exemplos**:

Listar todas as issues abertas atribuídas a &lt;username&gt; na empresa &lt;enterprise&gt;

```sh
x gt enterprise issue ls --enterprise <enterprise> --assignee <username>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt enterprise issue ls](#x-gt-enterprise-issue-ls) | Listar issues da empresa |
| [x gt enterprise issue info](#x-gt-enterprise-issue-info) | Obter informações da issue da empresa |


### x gt enterprise issue ls

Listar issues da empresa


- **Utilização**:

```sh
x gt enterprise|ent issue ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Endereço do espaço da empresa |
| `--direction` &lt;asc,desc&gt; | Direção de ordenação |
| `--sort` &lt;created,updated&gt; | Método de ordenação |
| `--state` &lt;open,progressing,closed,rejected&gt; | Estado da issue |
| `--labels` &lt;label(separator ,)&gt; | Filtro de etiquetas |
| `--milestone` &lt;id&gt; | ID do marco |
| `--assignee` &lt;username&gt; | Responsável |
| `--creator` &lt;username&gt; | Criador |
| `--program` &lt;project_name&gt; | Nome do programa |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt enterprise issue info

Obter informações da issue da empresa


- **Utilização**:

```sh
x gt enterprise|ent issue info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número da issue (distingue maiúsculas de minúsculas. Sem #) |
