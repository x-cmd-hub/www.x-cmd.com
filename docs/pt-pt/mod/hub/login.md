---
url: /pt-pt/mod/hub/login.md
---
# x hub login

Iniciar sessão / registar conta


::: tip
Login não bloqueante: enviar o URL apresentado ao utilizador para autorizar. O TOKEN e a configuração local já estão prontos; após a autorização (até 60s), as APIs e os subcomandos do x hub funcionam diretamente - entretanto, repetir em caso de 401 token_not_active.
:::


## Exemplos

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hub login website](#x-hub-login-website) | Abrir o navegador para iniciar sessão e autorizar |
| [x hub login wxqr](#x-hub-login-wxqr) | QR Code do WeChat no terminal, lê-o para iniciar sessão |
| [x hub login email](#x-hub-login-email) | Login por verificação de e-mail (requer um e-mail associado) |
| [x hub login agent](#x-hub-login-agent) | Não bloqueante: apresenta URL e TOKEN e sai com a configuração guardada; segue o HINT apresentado |


### x hub login website

Abrir o navegador para iniciar sessão e autorizar


- **Utilização**:

```sh
x hub login website
```

### x hub login wxqr

QR Code do WeChat no terminal, lê-o para iniciar sessão


- **Utilização**:

```sh
x hub login wxqr
```

### x hub login email

Login por verificação de e-mail (requer um e-mail associado)


- **Utilização**:

```sh
x hub login email
```

### x hub login agent

Não bloqueante: apresenta URL e TOKEN e sai com a configuração guardada; segue o HINT apresentado


- **Utilização**:

```sh
x hub login agent
```