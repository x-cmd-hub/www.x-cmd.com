---
url: /pt-br/mod/weixin/cookbook-2.md
---

# Conectar o WeChat a um agente de IA

O `x weixin` dá acesso a bots do WeChat. Com o `x claw`, você interage com agentes de IA direto do WeChat depois de entrar e iniciar o serviço do bot.

## Entrar no bot do WeChat

Primeiro, entre na conta do bot do WeChat:

```bash
x weixin login
```

![x weixin login](/pt-br/image/mod/weixin_login.webp)

Depois do login bem-sucedido, as credenciais são salvas localmente — não é preciso entrar novamente nos usos seguintes.

## Iniciar o serviço

Rode o comando abaixo para iniciar o serviço do bot do WeChat:

```bash
x weixin bot service start
```

O serviço roda em segundo plano.

## Iniciar o Claw

Em seguida, inicie o serviço do Claw:

```bash
x claw start
```

## Começar a usar

Envie uma mensagem para o **WeChatClawBot** no WeChat. O `x claw` recebe, processa e responde automaticamente pelo Claude Code.

![run](/pt-br/image/mod/claw.1_3.webp)
