---
url: /pt-pt/mod/gt/repo-tag.md
---
# x gt repo tag

gestão de etiquetas do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt repo tag ls](#x-gt-repo-tag-ls) | Listar etiquetas do repositório |
| [x gt repo tag create](#x-gt-repo-tag-create) | Criar etiqueta do repositório |


### x gt repo tag ls

Listar etiquetas do repositório


- **Utilização**:

```sh
x gt repo tag ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x gt repo tag create

Criar etiqueta do repositório


- **Utilização**:

```sh
x gt repo tag create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da etiqueta a criar |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--refs` &lt;branch_name&gt; | nome do ramo de partida |
| `--message` &lt;tag_msg&gt; | mensagem da etiqueta |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |
