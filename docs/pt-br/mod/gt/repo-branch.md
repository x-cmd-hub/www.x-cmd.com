---
url: /pt-br/mod/gt/repo-branch.md
---
# x gt repo branch

gestão de ramos do repositório

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gt repo branch ls](#x-gt-repo-branch-ls) | Listar os ramos do repositório |
| [x gt repo branch info](#x-gt-repo-branch-info) | Mostrar informação detalhada do ramo |
| [x gt repo branch create](#x-gt-repo-branch-create) | Criar ramo do repositório |
| [x gt repo branch default](#x-gt-repo-branch-default) | Definir a branch padrão do repositório |
| [x gt repo branch protection](#x-gt-repo-branch-protection) | gestão de ramos protegidos do repositório |


### x gt repo branch ls

Listar os ramos do repositório


- **Uso**:

```sh
x gt repo branch ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON brutos |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x gt repo branch info

Mostrar informação detalhada do ramo


- **Uso**:

```sh
x gt repo branch info [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo branch create

Criar ramo do repositório


- **Uso**:

```sh
x gt repo branch create [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--refs` &lt;branch&gt; | nome do ramo inicial |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo branch default

Definir a branch padrão do repositório


- **Uso**:

```sh
x gt repo branch default [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo branch protection

gestão de ramos protegidos do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt repo branch protection set](#x-gt-repo-branch-protection-set) | Definir a estratégia de ramos protegidos do repositório |
| [x gt repo branch protection edit](#x-gt-repo-branch-protection-edit) | Editar a estratégia de ramos protegidos do repositório |
| [x gt repo branch protection unset](#x-gt-repo-branch-protection-unset) | Remover a estratégia de ramos protegidos do repositório |


### x gt repo branch protection set

Definir a estratégia de ramos protegidos do repositório


- **Uso**:

```sh
x gt repo branch protection set [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON brutos |


### x gt repo branch protection edit

Editar a estratégia de ramos protegidos do repositório


- **Uso**:

```sh
x gt repo branch protection edit|ed [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo de destino ou carácter universal |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--pusher` &lt;admin&#124;none&#124;username(separator ;)&gt; | lista de nomes com permissão para push |
| `--merger` &lt;admin&#124;none&#124;username(separator ;)&gt; | lista de nomes com permissão para fusão |
| `--new_wildcard` &lt;wildcard&gt; | atualizar o novo carácter universal |


### x gt repo branch protection unset

Remover a estratégia de ramos protegidos do repositório


- **Uso**:

```sh
x gt repo branch protection unset [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do ramo de destino ou carácter universal |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
