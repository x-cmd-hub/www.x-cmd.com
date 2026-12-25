---
url: /pt-pt/mod/gl/repo.md
---
# x gl repo

Gestão de repositórios

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl repo ls](#x-gl-repo-ls) | Listar os repositórios do proprietário |
| [x gl repo export](#x-gl-repo-export) | Exportar os dados CSV do repositório |
| [x gl repo create](#x-gl-repo-create) | Criar repositório |
| [x gl repo edit](#x-gl-repo-edit) | Configurar o repositório |
| [x gl repo cl](#x-gl-repo-cl) | Clonar o repositório do Gitlab |
| [x gl repo member](/pt-pt/mod/gl/repo-member.md) | Gestão de membros do repositório |
| [x gl repo release](/pt-pt/mod/gl/repo-release.md) | Gestão de versões do repositório |
| [x gl repo mr](/pt-pt/mod/gl/repo-mr.md) | Gestão de merge requests do repositório |
| [x gl repo hook](/pt-pt/mod/gl/repo-hook.md) | Gestão de hooks do repositório |
| [x gl repo rename](#x-gl-repo-rename) | Mudar o nome do repositório |
| [x gl repo apply](#x-gl-repo-apply) | Gerir o repositório através da declaração de configuração |
| [x gl repo branch](/pt-pt/mod/gl/repo-branch.md) | Gestão de branches do repositório |
| [x gl repo info](#x-gl-repo-info) | Mostrar informações detalhadas do repositório |
| [x gl repo rm](#x-gl-repo-rm) | Remover o repositório |
| [x gl repo tag](/pt-pt/mod/gl/repo-tag.md) | Gestão de tags do repositório |
| [x gl repo label](/pt-pt/mod/gl/repo-label.md) | Gestão de etiquetas do repositório |


### x gl repo ls

Listar os repositórios do proprietário


- **Utilização**:

```sh
x gl repo ls [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do proprietário (por defeito, o utilizador atual) |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--visibility` |  | visibilidade do repositório |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--owned` | Propriedade do utilizador |
| `--page` | página de destino |
| `--per_page` | número de dados por página |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo export

Exportar os dados CSV do repositório


- **Utilização**:

```sh
x gl repo export [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do utilizador (por defeito, o utilizador autenticado) |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--visibility` |  | visibilidade do repositório |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--owned` | Propriedade do utilizador |


### x gl repo create

Criar repositório


- **Exemplos**:

criar um repositório público &lt;repo_name&gt; para o utilizador atual

```sh
x gl repo create --visibility public <repo_name>
```

criar um repositório &lt;repo_name&gt; para o grupo &lt;group_path&gt;

```sh
x gl repo create --group <group_path> <repo_name>
```

criar um repositório &lt;repo_name&gt; para o grupo &lt;group_path&gt;

```sh
x gl repo create <group_path>/<repo_name>
```

- **Utilização**:

```sh
x gl repo create [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do repositório |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--visibility` &lt;level&gt; |  | Ver o nível de visibilidade do repositório |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-p`, `--path` &lt;path&gt; | caminho do repositório |
| `--group`, `-g` &lt;group_path&#124;.id=group_id&gt; | Namespace do novo repositório ou .id=ID do namespace |
| `--default_branch` &lt;branch&gt; | Branch predefinido do projeto |
| `--tag_list` &lt;tag1,tag2&gt; | A lista de tags de um projeto |
| `--description` &lt;str&gt; | Descrição do projeto |
| `--ci_config_path` &lt;path&gt; | O caminho para o ficheiro de configuração de CI |
| `--initialize_with_readme` &lt;path&gt; | Se se deve criar um repositório Git apenas com um ficheiro README.md |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo edit

Configurar o repositório


- **Utilização**:

```sh
x gl repo edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--visibility` |  | Ver o nível de visibilidade do repositório |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--tag_list` &lt;tag1,tag2&gt; | A lista de tags de um repositório |
| `--description` | Descrição curta do repositório |
| `--default_branch` | O nome do branch predefinido |
| `--name` | O nome do repositório |
| `-p`, `--path` | Nome de repositório personalizado para o repositório |
| `-ci_config_path` | O caminho para o ficheiro de configuração de CI |
| `--yes`, `-y` | Ignorar a confirmação de remoção |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo cl

Clonar o repositório do Gitlab


- **Utilização**:

```sh
x gl repo cl|clone <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;repoPath&gt; (ownerPath predefinido: utilizador atual) |
| `#2` | diretório |


### x gl repo rename

Mudar o nome do repositório


- **Utilização**:

```sh
x gl repo rename [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Novo nome do repositório |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | Ignorar a confirmação de mudança de nome |


### x gl repo apply

Gerir o repositório através da declaração de configuração


- **Utilização**:

```sh
x gl repo apply
```

### x gl repo info

Mostrar informações detalhadas do repositório


- **Utilização**:

```sh
x gl repo info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--license` | Incluir os dados da licença do projeto |
| `--statistics` | Incluir as estatísticas do projeto. Disponível apenas para membros com função Reporter ou superior |
| `--with_custom_attributes` | Incluir atributos personalizados na resposta. (apenas administradores) |


### x gl repo rm

Remover o repositório


- **Utilização**:

```sh
x gl repo rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yes`, `-y` | Ignorar a confirmação de remoção |
