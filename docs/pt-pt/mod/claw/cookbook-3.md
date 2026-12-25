---
url: /pt-pt/mod/claw/cookbook-3.md
---

# Conectar com os chats de grupo do Feishu

Este guia ajuda a configurar e iniciar rapidamente a monitorização dos chats de grupo do Feishu. Segue os passos abaixo para conectar o bot a um grupo do Feishu e escolhe entre **comandos no chat privado** ou **comandos no terminal** para controlar a monitorização, conforme a tua preferência.

## Pré-requisitos

Antes de iniciar a monitorização dos chats de grupo, confirma que os requisitos a seguir estão atendidos:

- **O bot foi adicionado ao chat de grupo**: primeiro, adiciona o bot ao grupo do Feishu que tu queres monitorizar
- **O app tem a permissão "Receive all messages in group"**: solicite a permissão de app `im:message.group_msg` no [Feishu Developer Console](https://open.feishu.cn/app)

![feishu scope](/pt-pt/image/mod/claw.2_2.webp)

Com os pré-requisitos atendidos, tu podes escolher um dos dois métodos abaixo:

## Ativar a monitorização de chat de grupo pelo chat privado

> 💡 **Pré-requisito deste método**: o x claw precisa de estar a correr em segundo plano com pelo menos uma plataforma de IM conectada — o canal de chat privado não se limita ao Feishu. Tu podes enviar o comando no chat privado do **WeChat / Feishu / Telegram / WeChat Work** para ativar a monitorização dos grupos do Feishu. Guias de configuração: [WeChat](/pt-pt/mod/claw/cookbook-1.md) · [Feishu](/pt-pt/mod/claw/cookbook-2.md) · [WeChat Work](/pt-pt/mod/claw/cookbook-4.md) · [Telegram](/pt-pt/mod/claw/cookbook-5.md).

Basta enviar um comando no chat privado que ele abre o canal em segundo plano:

- **Ativar a monitorização de um grupo específico**: diz `"Help me enable monitoring for [Dev Tech Group]"`
- **Ativar a monitorização de todos os grupos**: diz `"Enable monitoring for all my Feishu groups"`

## Gerir as ligações de chat de grupo pelo terminal

Se tu preferes controlo preciso a partir do terminal local ou do servidor, segue estes passos:

### Etapa 1: conectar os chats de grupo

Conforme a tua necessidade, escolhe o comando correspondente:

- **Conectar um chat de grupo específico**:

```bash
# 1. Obtém o group ID (começa com oc_)
x feishu group ls
# 2. Substitui o ID abaixo pelo que tu acabaste de encontrar e executa
x claw connect feishu:oc_xxx
```

- **Conectar todos os chats de grupo**:

```bash
x claw connect feishu:groups

```

### Etapa 2: iniciar ou verificar o serviço

- **Se o `x claw` ainda não estiver a correr**, executa: `x claw start`
- **Se o `x claw` já estiver a correr**: não precisa de reiniciar — vai direto ao grupo do Feishu e testa a resposta do bot.

## Perguntas frequentes (FAQ)

### Q: Por que a IA às vezes demora para responder?

Isso acontece porque o x feishu usa um mecanismo de **polling adaptativo**. Para não bater nos limites de taxa da API do Feishu e otimizar o uso de recursos, o x feishu ajusta dinamicamente o intervalo de polling das mensagens com base na atividade recente de cada grupo:

| Atividade do grupo | Tempo desde a última mensagem | Intervalo de polling |
| --- | --- | --- |
| Ativo | Até 1 minuto | 2 segundos |
| Normal | Até 5 minutos | 10 segundos |
| Inativo | Mais de 5 minutos | 30 segundos |
