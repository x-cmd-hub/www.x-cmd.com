---
url: /pt-br/mod/gh/avatar.md
---
# x gh avatar

gerenciamento da agenda de endereços de usuários

## Exemplo

Adicionar o usuário &lt;user_path&gt; na agenda de endereços da sessão atual
Usar &lt;key&gt; registrado na agenda de endereços &lt;user_path&gt; para adicionar o usuário como colaborador do repositório


```sh
x gh avatar add <key> <user_path>
x gh repo collaborator add --repo <owner_repo> <key>

```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh avatar ls](#x-gh-avatar-ls) | Listar todas as agendas de endereços registradas na sessão atual |
| [x gh avatar add](#x-gh-avatar-add) | Adicionar ou editar a chave e o valor na agenda de endereços |
| [x gh avatar get](#x-gh-avatar-get) | Obter o valor do registro da agenda de endereços pela chave |


### x gh avatar ls

Listar todas as agendas de endereços registradas na sessão atual


- **Uso**:

```sh
x gh avatar ls
```

### x gh avatar add

Adicionar ou editar a chave e o valor na agenda de endereços


- **Uso**:

```sh
x gh avatar add|put <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda de endereços |
| `#2` | valor da agenda de endereços |


### x gh avatar get

Obter o valor do registro da agenda de endereços pela chave


- **Uso**:

```sh
x gh avatar get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda de endereços |
