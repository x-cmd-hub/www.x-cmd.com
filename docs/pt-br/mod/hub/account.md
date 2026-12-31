---
url: /pt-br/mod/hub/account.md
---
# x hub account

Gerenciamento de conta — ver informações, renomear, vincular, melhorar o plano

## Exemplo

Ver informações da conta (nome, região, e-mail, plano, uso de armazenamento)

```sh
x hub account info
```

Entrar/registar conta

```sh
x hub account login
```

Entrar com e-mail

```sh
x hub account login email <email>
```

Renomear conta

```sh
x hub account rename <new_name>
```

Vincular e-mail

```sh
x hub account bind email <email>
```

Fazer upgrade do plano da conta

```sh
x hub account upgrade --plan <plan>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | Entrar/registrar conta, registro automático se não existir |
| [x hub account logout](#x-hub-account-logout) | Sair da conta, apagar o token e as chaves locais |
| [x hub account info](#x-hub-account-info) | Ver informações da conta (nome, região, e-mail, plano) e o uso do armazenamento na nuvem |
| [x hub account rename](#x-hub-account-rename) | Renomear conta |
| [x hub account upgrade](#x-hub-account-upgrade) | Fazer upgrade do plano da conta (starter / pro, mensal ou anual) |
| [x hub account bind](#x-hub-account-bind) | Vincular e-mail, permite entrar com e-mail após a vinculação |
| [x hub account delete](#x-hub-account-delete) | Excluir conta (irreversível) |


### x hub account login

Entrar/registrar conta, registro automático se não existir



::: tip
Login não bloqueante: enviar a URL exibida ao usuário para autorizar. O TOKEN e a configuração local já estão prontos; após a autorização (até 60s), as APIs e os subcomandos do x hub funcionam diretamente - enquanto isso, repetir em caso de 401 token_not_active.
:::


- **Exemplo**:

Fazer login/criar conta (autenticação unificada), agentes de IA podem executar diretamente

```sh
x hub login
```

Abrir o navegador para autorizar o login (GitHub/WeChat/e-mail disponíveis no navegador)

```sh
x hub login website
```

Login por QR Code do WeChat direto no terminal (autenticação do proprietário, sem página de consentimento)

```sh
x hub login wxqr
```

Login direto por verificação de e-mail (autenticação do proprietário, sem página de consentimento)

```sh
x hub login email <email>
```

Login não bloqueante: exibe URL e TOKEN, configuração salva, retorna imediatamente

```sh
x hub login agent
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x hub account login website](#x-hub-account-login-website) | Abrir o navegador para fazer login e autorizar |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | QR Code do WeChat no terminal, escaneie para fazer login |
| [x hub account login email](#x-hub-account-login-email) | Login por verificação de e-mail (requer um e-mail vinculado) |
| [x hub account login agent](#x-hub-account-login-agent) | Não bloqueante: exibe URL e TOKEN e sai com a configuração salva; siga o HINT exibido |


### x hub account login website

Abrir o navegador para fazer login e autorizar


- **Uso**:

```sh
x hub account login website
```

### x hub account login wxqr

QR Code do WeChat no terminal, escaneie para fazer login


- **Uso**:

```sh
x hub account login wxqr
```

### x hub account login email

Login por verificação de e-mail (requer um e-mail vinculado)


- **Uso**:

```sh
x hub account login email
```

### x hub account login agent

Não bloqueante: exibe URL e TOKEN e sai com a configuração salva; siga o HINT exibido


- **Uso**:

```sh
x hub account login agent
```

### x hub account logout

Sair da conta, apagar o token e as chaves locais


- **Uso**:

```sh
x hub account logout
```

### x hub account info

Ver informações da conta (nome, região, e-mail, plano) e o uso do armazenamento na nuvem


- **Uso**:

```sh
x hub account info
```

### x hub account rename

Renomear conta


- **Uso**:

```sh
x hub account rename <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Novo nome da conta [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

Fazer upgrade do plano da conta (starter / pro, mensal ou anual)


- **Uso**:

```sh
x hub account upgrade
```

### x hub account bind

Vincular e-mail, permite entrar com e-mail após a vinculação


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | Vincular e-mail |


### x hub account bind email

Vincular e-mail


- **Uso**:

```sh
x hub account bind email <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Endereço de e-mail |


### x hub account delete

Excluir conta (irreversível)


- **Uso**:

```sh
x hub account delete
```