---
url: /pt-pt/mod/gl/repo-branch.md
---
# x gl repo branch

Gerenciamento de branches do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl repo branch ls](#x-gl-repo-branch-ls) | Listar os branches do repositório |
| [x gl repo branch info](#x-gl-repo-branch-info) | Obter informações do branch do repositório |
| [x gl repo branch rm](#x-gl-repo-branch-rm) | Excluir um branch do repositório |
| [x gl repo branch default](#x-gl-repo-branch-default) | Definir o branch padrão |
| [x gl repo branch protection](#x-gl-repo-branch-protection) | Gerenciamento de branches protegidos |


### x gl repo branch ls

Listar os branches do repositório


- **Utilização**:

```sh
x gl repo branch ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--search` &lt;owner/repo&gt; | Retornar a lista de branches que contêm a string de pesquisa |
| `--page` | página de destino |
| `--per_page` | número de dados por página |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo branch info

Obter informações do branch do repositório


- **Utilização**:

```sh
x gl repo branch info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo branch rm

Excluir um branch do repositório


- **Utilização**:

```sh
x gl repo branch rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--merged` | Excluir todos os branches que foram mesclados no branch padrão do repositório |


### x gl repo branch default

Definir o branch padrão


- **Utilização**:

```sh
x gl repo branch default [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo branch protection

Gerenciamento de branches protegidos


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gl repo branch protection info](#x-gl-repo-branch-protection-info) | Informações do branch protegido |
| [x gl repo branch protection ls](#x-gl-repo-branch-protection-ls) | Lista de branches protegidos |
| [x gl repo branch protection unset](#x-gl-repo-branch-protection-unset) | Remover a proteção do branch |
| [x gl repo branch protection set](#x-gl-repo-branch-protection-set) | Definir o branch como branch protegido |


### x gl repo branch protection info

Informações do branch protegido


- **Utilização**:

```sh
x gl repo branch protection info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo branch protection ls

Lista de branches protegidos


- **Utilização**:

```sh
x gl repo branch protection ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--search` | Nome ou parte do nome dos branches protegidos a pesquisar |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo branch protection unset

Remover a proteção do branch


- **Utilização**:

```sh
x gl repo branch protection unset [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |


### x gl repo branch protection set

Definir o branch como branch protegido


- **Utilização**:

```sh
x gl repo branch protection set [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--push_access_level` | Níveis de acesso permitidos para push (por padrão: 40) |
| `--merge_access_level` | Níveis de acesso permitidos para mesclar (por padrão: 40) |
| `--unprotect_access_level` | Níveis de acesso permitidos para remover a proteção (por padrão: 40) |
| `--allow_force_push` | Permitir que todos os usuários com acesso de push façam force push |
| `--json`, `-j` | Exibir dados JSON brutos |
