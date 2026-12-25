---
url: /pt-pt/mod/fjo/avatar.md
---
# x fjo avatar

Gestão do livro de endereços do utilizador

## Exemplos

Adicionar o utilizador &lt;user_path&gt; à agenda da sessão atual

```sh
x fjo avatar add <key> <user_path>
```

Usar &lt;key&gt; registado na agenda &lt;user_path&gt; para adicionar o utilizador como colaborador do repositório

```sh
x fjo repo collaborator add --repo <owner_repo> <key>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x fjo avatar ls](#x-fjo-avatar-ls) | Listar todas as agendas de endereços do registo da sessão atual |
| [x fjo avatar add](#x-fjo-avatar-add) | Adicionar ou editar a chave e o valor na agenda de endereços |
| [x fjo avatar get](#x-fjo-avatar-get) | Obter o valor do registo da agenda de endereços por chave |


### x fjo avatar ls

Listar todas as agendas de endereços do registo da sessão atual


- **Utilização**:

```sh
x fjo avatar ls
```

### x fjo avatar add

Adicionar ou editar a chave e o valor na agenda de endereços


- **Utilização**:

```sh
x fjo avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda de endereços |
| `#2` | valor da agenda de endereços |


### x fjo avatar get

Obter o valor do registo da agenda de endereços por chave


- **Utilização**:

```sh
x fjo avatar get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda de endereços |
