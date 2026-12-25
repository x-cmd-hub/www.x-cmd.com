---
url: /pt-pt/mod/hub/account.md
---
# x hub account

Gestão da conta — ver informações, mudar o nome, associar, melhorar o plano

## Exemplos

Ver informações da conta (nome, região, e-mail, plano, utilização do armazenamento)

```sh
x hub account info
```

Iniciar sessão/registar conta

```sh
x hub account login
```

Iniciar sessão com e-mail

```sh
x hub account login email <email>
```

Mudar o nome da conta

```sh
x hub account rename <new_name>
```

Associar e-mail

```sh
x hub account bind email <email>
```

Fazer upgrade do plano da conta

```sh
x hub account upgrade --plan <plan>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | Iniciar sessão/registar conta, registo automático se não existir |
| [x hub account logout](#x-hub-account-logout) | Terminar a sessão da conta, apagar o token e as chaves locais |
| [x hub account info](#x-hub-account-info) | Ver informações da conta (nome, região, e-mail, plano) e a utilização do armazenamento na nuvem |
| [x hub account rename](#x-hub-account-rename) | Mudar o nome da conta |
| [x hub account upgrade](#x-hub-account-upgrade) | Fazer upgrade do plano da conta (starter / pro, mensal ou anual) |
| [x hub account bind](#x-hub-account-bind) | Associar e-mail, permite iniciar sessão com e-mail após a associação |
| [x hub account delete](#x-hub-account-delete) | Eliminar conta (irreversível) |


### x hub account login

Iniciar sessão/registar conta, registo automático se não existir



::: tip
Login não bloqueante: enviar o URL apresentado ao utilizador para autorizar. O TOKEN e a configuração local já estão prontos; após a autorização (até 60s), as APIs e os subcomandos do x hub funcionam diretamente - entretanto, repetir em caso de 401 token_not_active.
:::


- **Exemplos**:

Iniciar sessão/criar conta (autenticação unificada), os agentes de IA podem executar diretamente

```sh
x hub login
```

Abrir o navegador para autorizar o início de sessão (GitHub/WeChat/e-mail disponíveis no navegador)

```sh
x hub login website
```

Login por QR Code do WeChat diretamente no terminal (autenticação do proprietário, sem página de consentimento)

```sh
x hub login wxqr
```

Login direto por verificação de e-mail (autenticação do proprietário, sem página de consentimento)

```sh
x hub login email <email>
```

Login não bloqueante: apresenta URL e TOKEN, guarda a configuração e devolve o controlo de imediato

```sh
x hub login agent
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x hub account login website](#x-hub-account-login-website) | Abrir o navegador para iniciar sessão e autorizar |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | QR Code do WeChat no terminal, lê-o para iniciar sessão |
| [x hub account login email](#x-hub-account-login-email) | Login por verificação de e-mail (requer um e-mail associado) |
| [x hub account login agent](#x-hub-account-login-agent) | Não bloqueante: apresenta URL e TOKEN e sai com a configuração guardada; segue o HINT apresentado |


### x hub account login website

Abrir o navegador para iniciar sessão e autorizar


- **Utilização**:

```sh
x hub account login website
```

### x hub account login wxqr

QR Code do WeChat no terminal, lê-o para iniciar sessão


- **Utilização**:

```sh
x hub account login wxqr
```

### x hub account login email

Login por verificação de e-mail (requer um e-mail associado)


- **Utilização**:

```sh
x hub account login email
```

### x hub account login agent

Não bloqueante: apresenta URL e TOKEN e sai com a configuração guardada; segue o HINT apresentado


- **Utilização**:

```sh
x hub account login agent
```

### x hub account logout

Terminar a sessão da conta, apagar o token e as chaves locais


- **Utilização**:

```sh
x hub account logout
```

### x hub account info

Ver informações da conta (nome, região, e-mail, plano) e a utilização do armazenamento na nuvem


- **Utilização**:

```sh
x hub account info
```

### x hub account rename

Mudar o nome da conta


- **Utilização**:

```sh
x hub account rename <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Novo nome da conta [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

Fazer upgrade do plano da conta (starter / pro, mensal ou anual)


- **Utilização**:

```sh
x hub account upgrade
```

### x hub account bind

Associar e-mail, permite iniciar sessão com e-mail após a associação


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | Associar e-mail |


### x hub account bind email

Associar e-mail


- **Utilização**:

```sh
x hub account bind email <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço de e-mail |


### x hub account delete

Eliminar conta (irreversível)


- **Utilização**:

```sh
x hub account delete
```