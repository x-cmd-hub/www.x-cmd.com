---
url: /pt-br/mod/hub/login.md
---
# x hub login

Fazer login / registrar conta


::: tip
Login não bloqueante: enviar a URL exibida ao usuário para autorizar. O TOKEN e a configuração local já estão prontos; após a autorização (até 60s), as APIs e os subcomandos do x hub funcionam diretamente - enquanto isso, repetir em caso de 401 token_not_active.
:::


## Exemplo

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

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hub login website](#x-hub-login-website) | Abrir o navegador para fazer login e autorizar |
| [x hub login wxqr](#x-hub-login-wxqr) | QR Code do WeChat no terminal, escaneie para fazer login |
| [x hub login email](#x-hub-login-email) | Login por verificação de e-mail (requer um e-mail vinculado) |
| [x hub login agent](#x-hub-login-agent) | Não bloqueante: exibe URL e TOKEN e sai com a configuração salva; siga o HINT exibido |


### x hub login website

Abrir o navegador para fazer login e autorizar


- **Uso**:

```sh
x hub login website
```

### x hub login wxqr

QR Code do WeChat no terminal, escaneie para fazer login


- **Uso**:

```sh
x hub login wxqr
```

### x hub login email

Login por verificação de e-mail (requer um e-mail vinculado)


- **Uso**:

```sh
x hub login email
```

### x hub login agent

Não bloqueante: exibe URL e TOKEN e sai com a configuração salva; siga o HINT exibido


- **Uso**:

```sh
x hub login agent
```