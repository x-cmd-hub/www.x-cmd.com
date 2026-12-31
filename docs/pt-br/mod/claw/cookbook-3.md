---
url: /pt-br/mod/claw/cookbook-3.md
---

# Conectar com os chats de grupo do Feishu

Este guia ajuda a configurar e iniciar rapidamente o monitoramento dos chats de grupo do Feishu. Siga os passos abaixo para conectar o bot a um grupo do Feishu e escolha entre **comandos no chat privado** ou **comandos no terminal** para controlar o monitoramento, conforme sua preferência.

## Pré-requisitos

Antes de iniciar o monitoramento dos chats de grupo, confirme que os requisitos a seguir estão atendidos:

- **O bot foi adicionado ao chat de grupo**: primeiro, adicione o bot ao grupo do Feishu que você quer monitorar
- **O app tem a permissão "Receive all messages in group"**: solicite a permissão de app `im:message.group_msg` no [Feishu Developer Console](https://open.feishu.cn/app)

![feishu scope](/pt-br/image/mod/claw.2_2.webp)

Com os pré-requisitos atendidos, você pode escolher um dos dois métodos abaixo:

## Ativar o monitoramento de chat de grupo pelo chat privado

> 💡 **Pré-requisito deste método**: o x claw precisa estar rodando em segundo plano com pelo menos uma plataforma de IM conectada — o canal de chat privado não se limita ao Feishu. Você pode enviar o comando no chat privado do **WeChat / Feishu / Telegram / WeChat Work** para ativar o monitoramento dos grupos do Feishu. Guias de configuração: [WeChat](/pt-br/mod/claw/cookbook-1.md) · [Feishu](/pt-br/mod/claw/cookbook-2.md) · [WeChat Work](/pt-br/mod/claw/cookbook-4.md) · [Telegram](/pt-br/mod/claw/cookbook-5.md).

Basta enviar um comando no chat privado que ele abre o canal em segundo plano:

- **Ativar o monitoramento de um grupo específico**: diga `"Help me enable monitoring for [Dev Tech Group]"`
- **Ativar o monitoramento de todos os grupos**: diga `"Enable monitoring for all my Feishu groups"`

## Gerenciar as conexões de chat de grupo pelo terminal

Se você prefere controle preciso a partir do terminal local ou do servidor, siga estes passos:

### Etapa 1: conectar os chats de grupo

Conforme a sua necessidade, escolha o comando correspondente:

- **Conectar um chat de grupo específico**:

```bash
# 1. Obtenha o group ID (começa com oc_)
x feishu group ls
# 2. Substitua o ID abaixo pelo que você acabou de encontrar e execute
x claw connect feishu:oc_xxx
```

- **Conectar todos os chats de grupo**:

```bash
x claw connect feishu:groups

```

### Etapa 2: iniciar ou verificar o serviço

- **Se o `x claw` ainda não estiver rodando**, rode: `x claw start`
- **Se o `x claw` já estiver rodando**: não precisa reiniciar — vá direto ao grupo do Feishu e teste a resposta do bot.

## Perguntas frequentes (FAQ)

### Q: Por que a IA às vezes demora para responder?

Isso acontece porque o x feishu usa um mecanismo de **polling adaptativo**. Para não bater nos limites de taxa da API do Feishu e otimizar o uso de recursos, o x feishu ajusta dinamicamente o intervalo de polling das mensagens com base na atividade recente de cada grupo:

| Atividade do grupo | Tempo desde a última mensagem | Intervalo de polling |
| --- | --- | --- |
| Ativo | Até 1 minuto | 2 segundos |
| Normal | Até 5 minutos | 10 segundos |
| Inativo | Mais de 5 minutos | 30 segundos |
