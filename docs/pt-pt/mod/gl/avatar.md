---
url: /pt-pt/mod/gl/avatar.md
---
# x gl avatar

Gerenciamento do catálogo de endereços de usuários

## Exemplos

Adicionar o usuário &lt;user_id&gt; na agenda da sessão atual
Usar o usuário &lt;user_id&gt; registrado na agenda &lt;key&gt; para adicioná-lo como membro do repositório


```sh
x gl avatar add <key> <user_id>
x gl repo member add --repo <owner/repo> <key>

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl avatar ls](#x-gl-avatar-ls) | Listar todas as agendas do registro da sessão atual |
| [x gl avatar add](#x-gl-avatar-add) | Adicionar ou editar a chave e o valor na agenda |
| [x gl avatar get](#x-gl-avatar-get) | Obter o valor do registro da agenda pela chave |


### x gl avatar ls

Listar todas as agendas do registro da sessão atual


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

Obter o valor do registro da agenda pela chave


- **Utilização**:

```sh
x gl avatar get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chave da agenda |
