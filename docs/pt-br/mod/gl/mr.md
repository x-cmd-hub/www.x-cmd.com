---
url: /pt-br/mod/gl/mr.md
---
# x gl mr

atalho para `x gl repo mr`

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gl mr ls](#x-gl-mr-ls) | Listar as solicitações de merge do repositório |
| [x gl mr create](#x-gl-mr-create) | Criar solicitacoes de merge no repositorio |
| [x gl mr edit](#x-gl-mr-edit) | Editar solicitacoes de merge do repositorio |
| [x gl mr merge](#x-gl-mr-merge) | Mesclar as solicitações de merge do repositório |
| [x gl mr rm](#x-gl-mr-rm) | Remover solicitacoes de merge do repositorio |
| [x gl mr info](#x-gl-mr-info) | Obter informações das solicitações de merge do repositório |


### x gl mr ls

Listar as solicitações de merge do repositório


- **Uso**:

```sh
x gl mr ls
```

### x gl mr create

Criar solicitacoes de merge no repositorio


- **Exemplo**:

No repositorio &lt;owner/repo&gt;, criar uma solicitação de merge intitulada &lt;title&gt; do branch &lt;source_branch&gt; para o branch &lt;target_branch&gt;

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **Uso**:

```sh
x gl mr create
```

### x gl mr edit

Editar solicitacoes de merge do repositorio


- **Exemplo**:

editar o título da solicitação de merge id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **Uso**:

```sh
x gl mr edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da solicitação de merge |


### x gl mr merge

Mesclar as solicitações de merge do repositório


- **Exemplo**:

Mesclar a solicitação de merge com id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl mr merge <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da solicitação de merge |


### x gl mr rm

Remover solicitacoes de merge do repositorio


- **Exemplo**:

remover a solicitação de merge com id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl mr rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da solicitação de merge |


### x gl mr info

Obter informações das solicitações de merge do repositório


- **Exemplo**:

obter as informações da solicitação de merge com id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl mr info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da solicitação de merge |
