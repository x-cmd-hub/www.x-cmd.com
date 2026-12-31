---
url: /pt-br/mod/gl/group.md
---
# x gl group

Gerenciamento de grupos

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gl group ls](#x-gl-group-ls) | Listar todos os grupos |
| [x gl group info](#x-gl-group-info) | Mostrar informação do grupo |
| [x gl group create](#x-gl-group-create) | Criar grupo |
| [x gl group edit](#x-gl-group-edit) | Atualizar grupo |
| [x gl group rm](#x-gl-group-rm) | Remover grupo |
| [x gl group member](#x-gl-group-member) | gestão de membros do grupo |
| [x gl group repo](#x-gl-group-repo) | gestão de repositórios do grupo |
| [x gl group mr](#x-gl-group-mr) | Listar os merge requests do grupo |
| [x gl group variable](#x-gl-group-variable) | gestão de variáveis de grupo |


### x gl group ls

Listar todos os grupos


- **Uso**:

```sh
x gl group ls
```

### x gl group info

Mostrar informação do grupo


- **Uso**:

```sh
x gl group info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;group_path&gt; ou .id=&lt;group_id&gt; |


### x gl group create

Criar grupo


- **Uso**:

```sh
x gl group create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do grupo |


### x gl group edit

Atualizar grupo


- **Uso**:

```sh
x gl group edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;group_path&gt; ou .id=&lt;group_id&gt; |


### x gl group rm

Remover grupo


- **Uso**:

```sh
x gl group rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;group_path&gt; ou .id=&lt;group_id&gt; |


### x gl group member

gestão de membros do grupo


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gl group member ls](#x-gl-group-member-ls) | Listar membros do grupo |
| [x gl group member info](#x-gl-group-member-info) | Mostrar informação do utilizador membro do grupo |
| [x gl group member add](#x-gl-group-member-add) | Adicionar membro do grupo |
| [x gl group member edit](#x-gl-group-member-edit) | Atualizar membro do grupo |
| [x gl group member rm](#x-gl-group-member-rm) | Remover membro do grupo |


### x gl group member ls

Listar membros do grupo


- **Uso**:

```sh
x gl group member ls
```

### x gl group member info

Mostrar informação do utilizador membro do grupo


- **Uso**:

```sh
x gl group member info <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;user_path&gt; ou .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member add

Adicionar membro do grupo


- **Uso**:

```sh
x gl group member add <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;user_path&gt; ou .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member edit

Atualizar membro do grupo


- **Uso**:

```sh
x gl group member edit|ed <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;user_path&gt; ou .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member rm

Remover membro do grupo


- **Uso**:

```sh
x gl group member rm <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;user_path&gt; ou .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group repo

gestão de repositórios do grupo


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gl group repo ls](#x-gl-group-repo-ls) | Listar todos os grupos |


### x gl group repo ls

Listar todos os grupos


- **Uso**:

```sh
x gl group repo ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID ou o caminho do grupo |


### x gl group mr

Listar os merge requests do grupo


- **Uso**:

```sh
x gl group mr
```

### x gl group variable

gestão de variáveis de grupo


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gl group variable ls](#x-gl-group-variable-ls) | Listar as variáveis de grupo |
| [x gl group variable info](#x-gl-group-variable-info) | Mostrar informação das variáveis de grupo |
| [x gl group variable create](#x-gl-group-variable-create) | Criar variável de grupo |
| [x gl group variable edit](#x-gl-group-variable-edit) | Atualizar variável de grupo |
| [x gl group variable rm](#x-gl-group-variable-rm) | Remover variável de grupo |


### x gl group variable ls

Listar as variáveis de grupo


- **Uso**:

```sh
x gl group variable ls
```

### x gl group variable info

Mostrar informação das variáveis de grupo


- **Uso**:

```sh
x gl group variable info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave de uma variável |


### x gl group variable create

Criar variável de grupo


- **Uso**:

```sh
x gl group variable create
```

### x gl group variable edit

Atualizar variável de grupo


- **Uso**:

```sh
x gl group variable edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave de uma variável |


### x gl group variable rm

Remover variável de grupo


- **Uso**:

```sh
x gl group variable rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave de uma variável |
