---
url: /pt-pt/mod/feishu/login.md
---
# x feishu login

Entrar para criar um bot do Feishu através da leitura de um código QR


::: tip Início de sessão do bot do Feishu (x feishu login)
Caso de uso: criar um bot inteligente do Feishu digitalizando um código QR com a aplicação Feishu

Este comando obtém app_id e app_secret e guarda-os automaticamente na configuração

Após uma sessão iniciada com sucesso, podes usar diretamente as funcionalidades do bot inteligente



Deteção automática do ambiente de execução:

  Terminal interativo - Modo bloqueante, aguarda a leitura do QR e guarda a configuração

  Não terminal (Agente/pipe) - Modo não bloqueante, devolve de imediato o código QR e a sessão



Fluxo de trabalho do agente:
  1. x feishu login          - Obter o código QR
  2. x feishu login --check   - Verificar o estado; guarda a configuração após uma leitura bem-sucedida
:::


## Exemplos

Digitaliza o código QR para iniciar sessão e criar o bot do Feishu

```sh
x feishu login
```

Verificar o estado do início de sessão (modo agente)

```sh
x feishu login --check
```

## Utilização

```sh
x feishu login
```