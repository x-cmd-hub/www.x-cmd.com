---
url: /pt-br/mod/feishu/login.md
---
# x feishu login

Entrar para criar um bot do Feishu via leitura de código QR


::: tip Login do bot do Feishu (x feishu login)
Caso de uso: criar um bot inteligente do Feishu escaneando um código QR com o aplicativo Feishu

Este comando obtém app_id e app_secret e os salva automaticamente na configuração

Após um login bem-sucedido, você pode usar diretamente as funcionalidades do bot inteligente



Detecção automática do ambiente de execução:

  Terminal interativo - Modo bloqueante, aguarda a leitura do QR e salva a configuração

  Não terminal (Agente/pipe) - Modo não bloqueante, retorna imediatamente o código QR e a sessão



Fluxo de trabalho do agente:
  1. x feishu login          - Obter o código QR
  2. x feishu login --check   - Verificar o status; salva a configuração após uma leitura bem-sucedida
:::


## Exemplo

Escaneie o código QR para fazer login e criar o bot do Feishu

```sh
x feishu login
```

Verificar o status de login (modo agente)

```sh
x feishu login --check
```

## Uso

```sh
x feishu login
```