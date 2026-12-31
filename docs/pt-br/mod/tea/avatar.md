---
url: /pt-br/mod/tea/avatar.md
---
# x tea avatar

gerenciamento da agenda de endereços de usuários

## Exemplo

Adicionar o usuário &lt;user_path&gt; à agenda de endereços da sessão atual

```sh
x tea avatar add <key> <user_path>
```

Usar &lt;key&gt; registrado na agenda de endereços &lt;user_path&gt; para adicionar o usuário como colaborador do repositório

```sh
x tea repo collaborator add --repo <owner_repo> <key>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x tea avatar ls](#x-tea-avatar-ls) | Listar todas as agendas de endereços do registro da sessão atual |
| [x tea avatar add](#x-tea-avatar-add) | Adicionar ou editar a chave e o valor no agenda de endereços |
| [x tea avatar get](#x-tea-avatar-get) | Obter o valor do registro do agenda de endereços por chave |


### x tea avatar ls

Listar todas as agendas de endereços do registro da sessão atual


- **Uso**:

```sh
x tea avatar ls
```

### x tea avatar add

Adicionar ou editar a chave e o valor no agenda de endereços


- **Uso**:

```sh
x tea avatar add|put <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave do agenda de endereços |
| `#2` | valor do agenda de endereços |


### x tea avatar get

Obter o valor do registro do agenda de endereços por chave


- **Uso**:

```sh
x tea avatar get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave do agenda de endereços |
