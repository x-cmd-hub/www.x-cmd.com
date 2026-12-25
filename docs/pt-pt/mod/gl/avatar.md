---
url: /pt-pt/mod/gl/avatar.md
---
# x gl avatar

Gestão do catálogo de endereços de utilizadores

## Exemplos

Adicionar o utilizador &lt;user_id&gt; à agenda da sessão atual
Usar o utilizador &lt;user_id&gt; registado na agenda &lt;key&gt; para o adicionar como membro do repositório


```sh
x gl avatar add <key> <user_id>
x gl repo member add --repo <owner/repo> <key>

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl avatar ls](#x-gl-avatar-ls) | Listar todas as agendas do registo da sessão atual |
| [x gl avatar add](#x-gl-avatar-add) | Adicionar ou editar a chave e o valor na agenda |
| [x gl avatar get](#x-gl-avatar-get) | Obter o valor do registo da agenda pela chave |


### x gl avatar ls

Listar todas as agendas do registo da sessão atual


- **Utilização**:

```sh
x gl avatar ls
```

### x gl avatar add

Adicionar ou editar a chave e o valor na agenda


- **Utilização**:

```sh
x gl avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda |
| `#2` | valor da agenda |


### x gl avatar get

Obter o valor do registo da agenda pela chave


- **Utilização**:

```sh
x gl avatar get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda |
