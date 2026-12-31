---
url: /pt-br/mod/cb/avatar.md
---
# x cb avatar

Gerenciamento da agenda de endereços de usuários

## Exemplo

Adicionar o usuário &lt;user_path&gt; à agenda de endereços da sessão atual

```sh
x cb avatar add <key> <user_path>
```

Usar &lt;key&gt; para adicionar como colaborador do repositório o usuário registrado na agenda de endereços como &lt;user_path&gt;

```sh
x cb repo collaborator add --repo <owner_repo> <key>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cb avatar ls](#x-cb-avatar-ls) | Listar todas as agendas de endereços do registro da sessão atual |
| [x cb avatar add](#x-cb-avatar-add) | Adicionar ou editar a chave e o valor no agenda de endereços |
| [x cb avatar get](#x-cb-avatar-get) | Obter o valor do registro do agenda de endereços por chave |


### x cb avatar ls

Listar todas as agendas de endereços do registro da sessão atual


- **Uso**:

```sh
x cb avatar ls
```

### x cb avatar add

Adicionar ou editar a chave e o valor no agenda de endereços


- **Uso**:

```sh
x cb avatar add|put <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave do agenda de endereços |
| `#2` | valor do agenda de endereços |


### x cb avatar get

Obter o valor do registro do agenda de endereços por chave


- **Uso**:

```sh
x cb avatar get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave do agenda de endereços |
