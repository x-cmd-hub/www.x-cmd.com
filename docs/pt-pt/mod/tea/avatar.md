---
url: /pt-pt/mod/tea/avatar.md
---
# x tea avatar

gestão do livro de endereços de utilizadores

## Exemplos

Adicionar o utilizador &lt;user_path&gt; ao livro de endereços da sessão atual

```sh
x tea avatar add <key> <user_path>
```

Usar &lt;key&gt; registada na agenda de endereços &lt;user_path&gt; para adicionar o utilizador como colaborador do repositório

```sh
x tea repo collaborator add --repo <owner_repo> <key>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tea avatar ls](#x-tea-avatar-ls) | Listar todas as agendas de endereços do registo da sessão atual |
| [x tea avatar add](#x-tea-avatar-add) | Adicionar ou editar a chave e o valor na agenda de endereços |
| [x tea avatar get](#x-tea-avatar-get) | Obter o valor do registo da agenda de endereços por chave |


### x tea avatar ls

Listar todas as agendas de endereços do registo da sessão atual


- **Utilização**:

```sh
x tea avatar ls
```

### x tea avatar add

Adicionar ou editar a chave e o valor na agenda de endereços


- **Utilização**:

```sh
x tea avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda de endereços |
| `#2` | valor da agenda de endereços |


### x tea avatar get

Obter o valor do registo da agenda de endereços por chave


- **Utilização**:

```sh
x tea avatar get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda de endereços |
