---
url: /pt-pt/mod/gl/repo-label.md
---
# x gl repo label

Gestão de etiquetas do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl repo label ls](#x-gl-repo-label-ls) | Listar as etiquetas do repositório |
| [x gl repo label create](#x-gl-repo-label-create) | Criar uma etiqueta do repositório |
| [x gl repo label get](#x-gl-repo-label-get) | Obter uma única etiqueta |
| [x gl repo label rm](#x-gl-repo-label-rm) | Eliminar uma etiqueta |


### x gl repo label ls

Listar as etiquetas do repositório


- **Utilização**:

```sh
x gl repo label ls [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--with_counts` |  | Se devem ser incluídas as contagens de issues e merge requests |
| `--include_ancestor_groups` |  | Devolver a lista de etiquetas que correspondem aos critérios de pesquisa |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--search` | Palavra-chave para filtrar as etiquetas |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo label create

Criar uma etiqueta do repositório


- **Utilização**:

```sh
x gl repo label create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome de uma etiqueta |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--color` | A cor da etiqueta indicada em notação hexadecimal de 6 dígitos com o sinal # à frente |
| `--description` | A descrição da etiqueta |
| `--priority` | A prioridade da etiqueta. Deve ser maior ou igual a zero, ou null para remover a prioridade |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo label get

Obter uma única etiqueta


- **Utilização**:

```sh
x gl repo label get [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--include_ancestor_groups` |  | Devolver a lista de etiquetas que correspondem aos critérios de pesquisa |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--label_id` | O ID ou o título de uma etiqueta do projeto |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo label rm

Eliminar uma etiqueta


- **Utilização**:

```sh
x gl repo label rm [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--label_id` | O ID ou o título de uma etiqueta do projeto |
| `--yes`, `-y` | Ignorar a confirmação de remoção |
