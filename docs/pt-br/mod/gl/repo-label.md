---
url: /pt-br/mod/gl/repo-label.md
---
# x gl repo label

Gerenciamento de rótulos do repositório

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gl repo label ls](#x-gl-repo-label-ls) | Listar os rótulos do repositório |
| [x gl repo label create](#x-gl-repo-label-create) | Criar um rótulo do repositório |
| [x gl repo label get](#x-gl-repo-label-get) | Obter um único rótulo |
| [x gl repo label rm](#x-gl-repo-label-rm) | Excluir um rótulo |


### x gl repo label ls

Listar os rótulos do repositório


- **Uso**:

```sh
x gl repo label ls [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--with_counts` |  | Se devem ser incluídas as contagens de issues e merge requests |
| `--include_ancestor_groups` |  | Retornar a lista de rótulos que correspondem aos critérios de pesquisa |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--search` | Palavra-chave para filtrar os rótulos |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo label create

Criar um rótulo do repositório


- **Uso**:

```sh
x gl repo label create [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome de um rótulo |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--color` | A cor do rótulo indicada em notação hexadecimal de 6 dígitos com o sinal # à frente |
| `--description` | A descrição do rótulo |
| `--priority` | A prioridade do rótulo. Deve ser maior ou igual a zero, ou null para remover a prioridade |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo label get

Obter um único rótulo


- **Uso**:

```sh
x gl repo label get [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--include_ancestor_groups` |  | Retornar a lista de rótulos que correspondem aos critérios de pesquisa |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--label_id` | O ID ou o título de um rótulo do projeto |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo label rm

Excluir um rótulo


- **Uso**:

```sh
x gl repo label rm [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--label_id` | O ID ou o título de um rótulo do projeto |
| `--yes`, `-y` | Ignorar a confirmação de remoção |
