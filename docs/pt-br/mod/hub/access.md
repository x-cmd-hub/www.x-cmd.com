---
url: /pt-br/mod/hub/access.md
---
# x hub access

Controle de acesso — definir arquivos como públicos ou conceder acesso a usuários específicos

## Exemplo

Tornar um arquivo na nuvem publicamente acessível

```sh
x hub access set --public <path>
```

Conceder a um usuário acesso ao arquivo na nuvem

```sh
x hub access set --user <username> <path>
```

Conceder acesso ao arquivo na nuvem a vários usuários (separados por vírgula)

```sh
x hub access set --user <user1>,<user2>,<user3> <path>
```

Remover todo o acesso ao arquivo de não proprietários

```sh
x hub access unset <path>
```

Revogar o acesso de um usuário específico

```sh
x hub access unset --user <username> <path>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hub access set](#x-hub-access-set) | Definir permissões de acesso ao arquivo (público ou usuários específicos) |
| [x hub access unset](#x-hub-access-unset) | Revogar o acesso; sem --user remove todos os não proprietários, com --user remove usuários específicos |


### x hub access set

Definir permissões de acesso ao arquivo (público ou usuários específicos)


- **Uso**:

```sh
x hub access set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo na nuvem |


### x hub access unset

Revogar o acesso; sem --user remove todos os não proprietários, com --user remove usuários específicos


- **Uso**:

```sh
x hub access unset <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` |  |
