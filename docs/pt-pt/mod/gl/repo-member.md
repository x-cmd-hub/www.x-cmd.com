---
url: /pt-pt/mod/gl/repo-member.md
---
# x gl repo member

Gerenciamento de membros do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl repo member ls](#x-gl-repo-member-ls) | Listar os membros do repositório |
| [x gl repo member info](#x-gl-repo-member-info) | Mostrar as informações do usuário membro do repositório |
| [x gl repo member add](#x-gl-repo-member-add) | Adicionar membro ao repositório |
| [x gl repo member edit](#x-gl-repo-member-edit) | Atualizar membro do repositório |
| [x gl repo member rm](#x-gl-repo-member-rm) | Remover membro do repositório |


### x gl repo member ls

Listar os membros do repositório


- **Utilização**:

```sh
x gl repo member|collaborator ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--query` | Procurar usuários específicos |
| `--skip_users` | Filtrar os usuários com o ID especificado |
| `--show_seat_info` | Mostrar as informações de vaga dos usuários |
| `--page` | página de destino |
| `--per_page` | número de dados por página |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo member info

Mostrar as informações do usuário membro do repositório


- **Utilização**:

```sh
x gl repo member|collaborator info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;user_path&gt; ou .id=&lt;user_id&gt; |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo member add

Adicionar membro ao repositório


- **Exemplos**:

Adicionar o usuário &lt;user_path&gt; como desenvolvedor (nível de acesso 30) ao repositório &lt;owner/repo&gt;

```sh
x gl repo member add --repo <owner/repo> --access_level developer <user_path>
```

- **Utilização**:

```sh
x gl repo member|collaborator add [OPTIONS] [FLAGS] <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;user_path&gt; ou .id=&lt;user_id&gt; |
| `#n` |  |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | Um nível de acesso válido |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--expires_at` | Uma string de data no formato YEAR-MONTH-DAY |
| `--invite_source` | A origem do convite que inicia o processo de criação do membro |
| `--tasks_to_be_done` | Tarefas nas quais o convidado deve se concentrar |
| `--tasks_repo_id` | O ID do projeto no qual criar os issues de tarefa |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo member edit

Atualizar membro do repositório


- **Utilização**:

```sh
x gl repo member|collaborator edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;user_path&gt; ou .id=&lt;user_id&gt; |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | Um nível de acesso válido |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--expires_at` | Uma string de data no formato YEAR-MONTH-DAY |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo member rm

Remover membro do repositório


- **Utilização**:

```sh
x gl repo member|collaborator rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;user_path&gt; ou .id=&lt;user_id&gt; |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--unassign_issuables` | Desatribuir itens atribuíveis |
| `--yes`, `-y` | Ignorar a confirmação de remoção |
