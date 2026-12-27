---
url: /pt-pt/mod/gl/repo-tag.md
---
# x gl repo tag

Gerenciamento de tags do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl repo tag ls](#x-gl-repo-tag-ls) | Listar as tags do repositório |
| [x gl repo tag info](#x-gl-repo-tag-info) | Mostrar informações da tag do repositório |
| [x gl repo tag create](#x-gl-repo-tag-create) | Criar uma tag do repositório |
| [x gl repo tag rm](#x-gl-repo-tag-rm) | Remover uma tag do repositório |


### x gl repo tag ls

Listar as tags do repositório


- **Utilização**:

```sh
x gl repo tag ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--order_by` | Retornar as tags ordenadas por nome ou por campos de atualização. O padrão é updated |
| `--sort` | Retornar as tags ordenadas em ordem asc ou desc. O padrão é desc |
| `--include_html_description` | Retornar a lista de tags que correspondem aos critérios de pesquisa |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo tag info

Mostrar informações da tag do repositório


- **Utilização**:

```sh
x gl repo tag info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da tag |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo tag create

Criar uma tag do repositório


- **Utilização**:

```sh
x gl repo tag create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da tag |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--ref` | Criar uma tag usando o SHA de um commit, outro nome de tag ou um nome de branch |
| `--message` | Cria uma tag anotada |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo tag rm

Remover uma tag do repositório


- **Utilização**:

```sh
x gl repo tag rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da tag |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignorar a confirmação de remoção |
