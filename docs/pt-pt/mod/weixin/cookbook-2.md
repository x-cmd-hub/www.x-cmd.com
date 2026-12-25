---
url: /pt-pt/mod/weixin/cookbook-2.md
---

# Conectar o WeChat a um agente de IA

O `x weixin` dá acesso a bots do WeChat. Com o `x claw`, tu interages com agentes de IA direto do WeChat depois de entrar e iniciar o serviço do bot.

## Entrar no bot do WeChat

Primeiro, entre na conta do bot do WeChat:

```bash
x weixin login
```

![x weixin login](/pt-pt/image/mod/weixin_login.webp)

Depois do login bem-sucedido, as credenciais são salvas localmente — não é preciso entrar novamente nos usos seguintes.

## Iniciar o serviço

Executa o comando abaixo para iniciar o serviço do bot do WeChat:

```bash
x weixin bot service start
```

O serviço executa em segundo plano.

## Iniciar o Claw

Em seguida, inicia o serviço do Claw:

```bash
x claw start
```

## Começar a usar

Envia uma mensagem para o **WeChatClawBot** no WeChat. O `x claw` recebe, processa e responde automaticamente pelo Claude Code.

![run](/pt-pt/image/mod/claw.1_3.webp)
