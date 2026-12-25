---
url: /pt-pt/mod/gh/avatar.md
---
# x gh avatar

gestão do livro de endereços de utilizadores

## Exemplos

Adicionar o utilizador &lt;user_path&gt; ao livro de endereços da sessão atual
Usar &lt;key&gt; registada no livro de endereços &lt;user_path&gt; para adicionar o utilizador como colaborador do repositório


```sh
x gh avatar add <key> <user_path>
x gh repo collaborator add --repo <owner_repo> <key>

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh avatar ls](#x-gh-avatar-ls) | Listar todos os livros de endereços registados na sessão atual |
| [x gh avatar add](#x-gh-avatar-add) | Adicionar ou editar a chave e o valor no livro de endereços |
| [x gh avatar get](#x-gh-avatar-get) | Obter o valor do registo do livro de endereços pela chave |


### x gh avatar ls

Listar todos os livros de endereços registados na sessão atual


- **Utilização**:

```sh
x gh avatar ls
```

### x gh avatar add

Adicionar ou editar a chave e o valor no livro de endereços


- **Utilização**:

```sh
x gh avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave do livro de endereços |
| `#2` | valor do livro de endereços |


### x gh avatar get

Obter o valor do registo do livro de endereços pela chave


- **Utilização**:

```sh
x gh avatar get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave do livro de endereços |
