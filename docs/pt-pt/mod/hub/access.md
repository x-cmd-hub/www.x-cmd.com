---
url: /pt-pt/mod/hub/access.md
---
# x hub access

Controlo de acesso — definir ficheiros como públicos ou conceder acesso a utilizadores específicos

## Exemplos

Tornar um ficheiro na nuvem acessível publicamente

```sh
x hub access set --public <path>
```

Conceder a um utilizador acesso ao ficheiro na nuvem

```sh
x hub access set --user <username> <path>
```

Conceder acesso ao ficheiro na nuvem a vários utilizadores (separados por vírgula)

```sh
x hub access set --user <user1>,<user2>,<user3> <path>
```

Remover todo o acesso de não proprietários ao ficheiro

```sh
x hub access unset <path>
```

Revogar o acesso de um utilizador específico

```sh
x hub access unset --user <username> <path>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hub access set](#x-hub-access-set) | Definir permissões de acesso ao ficheiro (público ou utilizadores específicos) |
| [x hub access unset](#x-hub-access-unset) | Revogar o acesso; sem --user remove todos os não proprietários, com --user remove utilizadores específicos |


### x hub access set

Definir permissões de acesso ao ficheiro (público ou utilizadores específicos)


- **Utilização**:

```sh
x hub access set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro na nuvem |


### x hub access unset

Revogar o acesso; sem --user remove todos os não proprietários, com --user remove utilizadores específicos


- **Utilização**:

```sh
x hub access unset <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` |  |
