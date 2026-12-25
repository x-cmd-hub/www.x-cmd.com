---
url: /pt-pt/mod/gt/repo-branch.md
---
# x gt repo branch

gestão de ramos do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt repo branch ls](#x-gt-repo-branch-ls) | Listar os ramos do repositório |
| [x gt repo branch info](#x-gt-repo-branch-info) | Mostrar informação detalhada do ramo |
| [x gt repo branch create](#x-gt-repo-branch-create) | Criar ramo do repositório |
| [x gt repo branch default](#x-gt-repo-branch-default) | Definir o ramo predefinido do repositório |
| [x gt repo branch protection](#x-gt-repo-branch-protection) | gestão de ramos protegidos do repositório |


### x gt repo branch ls

Listar os ramos do repositório


- **Utilização**:

```sh
x gt repo branch ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON em bruto |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x gt repo branch info

Mostrar informação detalhada do ramo


- **Utilização**:

```sh
x gt repo branch info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo branch create

Criar ramo do repositório


- **Utilização**:

```sh
x gt repo branch create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--refs` &lt;branch&gt; | nome do ramo inicial |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo branch default

Definir o ramo predefinido do repositório


- **Utilização**:

```sh
x gt repo branch default [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo branch protection

gestão de ramos protegidos do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt repo branch protection set](#x-gt-repo-branch-protection-set) | Definir a estratégia de ramos protegidos do repositório |
| [x gt repo branch protection edit](#x-gt-repo-branch-protection-edit) | Editar a estratégia de ramos protegidos do repositório |
| [x gt repo branch protection unset](#x-gt-repo-branch-protection-unset) | Remover a estratégia de ramos protegidos do repositório |


### x gt repo branch protection set

Definir a estratégia de ramos protegidos do repositório


- **Utilização**:

```sh
x gt repo branch protection set [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo branch protection edit

Editar a estratégia de ramos protegidos do repositório


- **Utilização**:

```sh
x gt repo branch protection edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo de destino ou carácter universal |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--pusher` &lt;admin&#124;none&#124;username(separator ;)&gt; | lista de nomes com permissão para push |
| `--merger` &lt;admin&#124;none&#124;username(separator ;)&gt; | lista de nomes com permissão para fusão |
| `--new_wildcard` &lt;wildcard&gt; | atualizar o novo carácter universal |


### x gt repo branch protection unset

Remover a estratégia de ramos protegidos do repositório


- **Utilização**:

```sh
x gt repo branch protection unset [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo de destino ou carácter universal |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
