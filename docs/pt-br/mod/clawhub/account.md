---
url: /pt-br/mod/clawhub/account.md
---
# x clawhub account

Gerenciamento de contas (whoami/login/logout)

## Exemplo

Verificar se está autenticado

```sh
x clawhub is-login
```

Ver informações da conta conectada

```sh
x clawhub account whoami
```

Entrar com token

```sh
x clawhub account login clh_xxxx
```

Sair e limpar o token local

```sh
x clawhub account logout
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x clawhub account is-login](#x-clawhub-account-is-login) | Verificar se está autenticado (retorna 0 se autenticado, 1 caso contrário) |
| [x clawhub account whoami](#x-clawhub-account-whoami) | Ver informações da conta conectada |
| [x clawhub account login](#x-clawhub-account-login) | Entrar na conta ClawHub |
| [x clawhub account logout](#x-clawhub-account-logout) | Sair da conta, limpar o token local |


### x clawhub account is-login

Verificar se está autenticado (retorna 0 se autenticado, 1 caso contrário)


- **Uso**:

```sh
x clawhub account is-login
```

### x clawhub account whoami

Ver informações da conta conectada


- **Uso**:

```sh
x clawhub account whoami
```

### x clawhub account login

Entrar na conta ClawHub


- **Exemplo**:

Entrar no ClawHub com token Bearer

```sh
x clawhub login clh_xxxx
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x clawhub account login token](#x-clawhub-account-login-token) | Entrar com token Bearer |


### x clawhub account login token

Entrar com token Bearer


- **Uso**:

```sh
x clawhub account login token <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Token Bearer do ClawHub (começa com clh_) |


### x clawhub account logout

Sair da conta, limpar o token local


- **Uso**:

```sh
x clawhub account logout
```