---
url: /pt-br/mod/gt/avatar.md
---
# x gt avatar

Gerenciamento da agenda de endereços do usuário

## Exemplo

Adicionar o usuário &lt;user_path&gt; à agenda de endereços da sessão atual
Usar a &lt;key&gt; registrada na agenda de endereços &lt;user_path&gt; para adicionar o usuário como colaborador do repositório


```sh
x gt avatar add <key> <user_path>
x gt repo collaborator add --repo <owner_repo> <key>

```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gt avatar ls](#x-gt-avatar-ls) | Listar todas as agendas de endereços do registro atual |
| [x gt avatar add](#x-gt-avatar-add) | Adicionar ou editar a chave e o valor na agenda de endereços |
| [x gt avatar get](#x-gt-avatar-get) | Obter o valor do registro da agenda pela chave |


### x gt avatar ls

Listar todas as agendas de endereços do registro atual


- **Uso**:

```sh
x gt avatar ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--raw` | Formato de saída como chave=valor |


### x gt avatar add

Adicionar ou editar a chave e o valor na agenda de endereços


- **Uso**:

```sh
x gt avatar add|put <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Chave da agenda de endereços |
| `#2` | Valor da agenda de endereços |


### x gt avatar get

Obter o valor do registro da agenda pela chave


- **Uso**:

```sh
x gt avatar get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Chave da agenda de endereços |
