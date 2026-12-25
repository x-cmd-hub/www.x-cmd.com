---
url: /pt-pt/mod/cb/avatar.md
---
# x cb avatar

Gestão do livro de endereços de utilizadores

## Exemplos

Adicionar o utilizador &lt;user_path&gt; ao livro de endereços da sessão atual

```sh
x cb avatar add <key> <user_path>
```

Usar &lt;key&gt; para adicionar como colaborador do repositório o utilizador registado no livro de endereços como &lt;user_path&gt;

```sh
x cb repo collaborator add --repo <owner_repo> <key>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cb avatar ls](#x-cb-avatar-ls) | Listar todas as agendas de endereços do registo da sessão atual |
| [x cb avatar add](#x-cb-avatar-add) | Adicionar ou editar a chave e o valor na agenda de endereços |
| [x cb avatar get](#x-cb-avatar-get) | Obter o valor do registo da agenda de endereços por chave |


### x cb avatar ls

Listar todas as agendas de endereços do registo da sessão atual


- **Utilização**:

```sh
x cb avatar ls
```

### x cb avatar add

Adicionar ou editar a chave e o valor na agenda de endereços


- **Utilização**:

```sh
x cb avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda de endereços |
| `#2` | valor da agenda de endereços |


### x cb avatar get

Obter o valor do registo da agenda de endereços por chave


- **Utilização**:

```sh
x cb avatar get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda de endereços |
