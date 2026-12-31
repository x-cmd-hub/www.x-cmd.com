---
url: /pt-br/mod/gt/repo-commit.md
---
# x gt repo commit

gestão de commits do repositório

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gt repo commit ls](#x-gt-repo-commit-ls) | Listar toda a informação de commits do repositório |
| [x gt repo commit info](#x-gt-repo-commit-info) | Mostrar informação detalhada do commit |
| [x gt repo commit diff](#x-gt-repo-commit-diff) | Mostrar a diferença entre commits |


### x gt repo commit ls

Listar toda a informação de commits do repositório


- **Uso**:

```sh
x gt repo commit ls [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | SHA do commit base ou nome do ramo |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `-p`, `--path` &lt;filer_path&gt; | filtrar por caminho do arquivo do repositório |
| `--author` &lt;user&#124;email&gt; | filtrar por e-mail ou nome de usuário |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo commit info

Mostrar informação detalhada do commit


- **Uso**:

```sh
x gt repo commit info [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | SHA do commit base ou nome do ramo |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo commit diff

Mostrar a diferença entre commits


- **Uso**:

```sh
x gt repo commit diff [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--base` &lt;branch&#124;commit SHA&gt; | SHA do commit base ou nome do ramo |
| `--head` &lt;branch&#124;commit SHA&gt; | SHA do commit de destino ou nome do ramo |
