---
url: /es/mod/weixin/cookbook-2.md
---

# Conectar WeChat con un agente de IA

`x weixin` da acceso al bot de WeChat. Con `x claw`, tras iniciar sesión y arrancar el servicio del bot, puedes interactuar con agentes de IA directamente desde WeChat.

## Iniciar sesión en el bot de WeChat

Primero, inicia sesión en la cuenta del bot de WeChat:

```bash
x weixin login
```

![x weixin login](/es/image/mod/weixin_login.webp)

Tras iniciar sesión correctamente, las credenciales quedan guardadas localmente, así que no hace falta volver a iniciar sesión más adelante.

## Arrancar el servicio

Ejecuta el siguiente comando para arrancar el servicio del bot de WeChat:

```bash
x weixin bot service start
```

El servicio se ejecuta en segundo plano.

## Arrancar Claw

A continuación, arranca el servicio de Claw:

```bash
x claw start
```

## Empezar a usarlo

Envía un mensaje a **WeChatClawBot** en WeChat. `x claw` lo recibe, lo procesa y responde automáticamente a través de Claude Code.

![run](/es/image/mod/claw.1_3.webp)
