---
url: /pt-pt/mod/clawhub/account.md
---
# x clawhub account

Gestão de contas (whoami/login/logout)

## Exemplos

Verificar se a sessão está autenticada

```sh
x clawhub is-login
```

Ver informações da conta com sessão iniciada

```sh
x clawhub account whoami
```

Iniciar sessão com token

```sh
x clawhub account login clh_xxxx
```

Terminar sessão e limpar o token local

```sh
x clawhub account logout
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x clawhub account is-login](#x-clawhub-account-is-login) | Verificar se a sessão está autenticada (devolve 0 se autenticada, 1 caso contrário) |
| [x clawhub account whoami](#x-clawhub-account-whoami) | Ver informações da conta com sessão iniciada |
| [x clawhub account login](#x-clawhub-account-login) | Iniciar sessão na conta ClawHub |
| [x clawhub account logout](#x-clawhub-account-logout) | Terminar a sessão da conta, limpar o token local |


### x clawhub account is-login

Verificar se a sessão está autenticada (devolve 0 se autenticada, 1 caso contrário)


- **Utilização**:

```sh
x clawhub account is-login
```

### x clawhub account whoami

Ver informações da conta com sessão iniciada


- **Utilização**:

```sh
x clawhub account whoami
```

### x clawhub account login

Iniciar sessão na conta ClawHub


- **Exemplos**:

Iniciar sessão no ClawHub com token Bearer

```sh
x clawhub login clh_xxxx
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x clawhub account login token](#x-clawhub-account-login-token) | Iniciar sessão com token Bearer |


### x clawhub account login token

Iniciar sessão com token Bearer


- **Utilização**:

```sh
x clawhub account login token <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Token Bearer do ClawHub (começa com clh_) |


### x clawhub account logout

Terminar a sessão da conta, limpar o token local


- **Utilização**:

```sh
x clawhub account logout
```