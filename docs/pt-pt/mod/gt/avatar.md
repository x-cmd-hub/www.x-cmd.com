---
url: /pt-pt/mod/gt/avatar.md
---
# x gt avatar

Gestão do livro de endereços do utilizador

## Exemplos

Adicionar o utilizador &lt;user_path&gt; à agenda de endereços da sessão atual
Usar a &lt;key&gt; registada na agenda de endereços &lt;user_path&gt; para adicionar o utilizador como colaborador do repositório


```sh
x gt avatar add <key> <user_path>
x gt repo collaborator add --repo <owner_repo> <key>

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt avatar ls](#x-gt-avatar-ls) | Listar todas as agendas de endereços do registo atual |
| [x gt avatar add](#x-gt-avatar-add) | Adicionar ou editar a chave e o valor no livro de endereços |
| [x gt avatar get](#x-gt-avatar-get) | Obter o valor do registo da agenda pela chave |


### x gt avatar ls

Listar todas as agendas de endereços do registo atual


- **Utilização**:

```sh
x gt avatar ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--raw` | Formato de saída como chave=valor |


### x gt avatar add

Adicionar ou editar a chave e o valor no livro de endereços


- **Utilização**:

```sh
x gt avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Chave da agenda de endereços |
| `#2` | Valor da agenda de endereços |


### x gt avatar get

Obter o valor do registo da agenda pela chave


- **Utilização**:

```sh
x gt avatar get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Chave da agenda de endereços |
