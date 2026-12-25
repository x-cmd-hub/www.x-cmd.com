---
url: /pt-pt/mod/gl/mr.md
---
# x gl mr

atalho para `x gl repo mr`

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl mr ls](#x-gl-mr-ls) | Listar os pedidos de merge do repositório |
| [x gl mr create](#x-gl-mr-create) | Criar pedidos de merge no repositório |
| [x gl mr edit](#x-gl-mr-edit) | Editar pedidos de merge do repositório |
| [x gl mr merge](#x-gl-mr-merge) | Integrar os pedidos de merge do repositório |
| [x gl mr rm](#x-gl-mr-rm) | Remover pedidos de merge do repositório |
| [x gl mr info](#x-gl-mr-info) | Obter informações dos pedidos de merge do repositório |


### x gl mr ls

Listar os pedidos de merge do repositório


- **Utilização**:

```sh
x gl mr ls
```

### x gl mr create

Criar pedidos de merge no repositório


- **Exemplos**:

No repositório &lt;owner/repo&gt;, criar um pedido de merge intitulado &lt;title&gt; do branch &lt;source_branch&gt; para o branch &lt;target_branch&gt;

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **Utilização**:

```sh
x gl mr create
```

### x gl mr edit

Editar pedidos de merge do repositório


- **Exemplos**:

editar o título do pedido de merge id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **Utilização**:

```sh
x gl mr edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do pedido de merge |


### x gl mr merge

Integrar os pedidos de merge do repositório


- **Exemplos**:

Integrar o pedido de merge com id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **Utilização**:

```sh
x gl mr merge <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do pedido de merge |


### x gl mr rm

Remover pedidos de merge do repositório


- **Exemplos**:

remover o pedido de merge com id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **Utilização**:

```sh
x gl mr rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do pedido de merge |


### x gl mr info

Obter informações dos pedidos de merge do repositório


- **Exemplos**:

obter as informações do pedido de merge com id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **Utilização**:

```sh
x gl mr info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do pedido de merge |
