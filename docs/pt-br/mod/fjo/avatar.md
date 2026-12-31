---
url: /pt-br/mod/fjo/avatar.md
---
# x fjo avatar

Gerenciamento da agenda de endereços do usuário

## Exemplo

Adicionar o usuário &lt;user_path&gt; à agenda da sessão atual

```sh
x fjo avatar add <key> <user_path>
```

Usar &lt;key&gt; registrado na agenda &lt;user_path&gt; para adicionar o usuário como colaborador do repositório

```sh
x fjo repo collaborator add --repo <owner_repo> <key>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x fjo avatar ls](#x-fjo-avatar-ls) | Listar todas as agendas de endereços do registro da sessão atual |
| [x fjo avatar add](#x-fjo-avatar-add) | Adicionar ou editar a chave e o valor no agenda de endereços |
| [x fjo avatar get](#x-fjo-avatar-get) | Obter o valor do registro do agenda de endereços por chave |


### x fjo avatar ls

Listar todas as agendas de endereços do registro da sessão atual


- **Uso**:

```sh
x fjo avatar ls
```

### x fjo avatar add

Adicionar ou editar a chave e o valor no agenda de endereços


- **Uso**:

```sh
x fjo avatar add|put <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave do agenda de endereços |
| `#2` | valor do agenda de endereços |


### x fjo avatar get

Obter o valor do registro do agenda de endereços por chave


- **Uso**:

```sh
x fjo avatar get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave do agenda de endereços |
