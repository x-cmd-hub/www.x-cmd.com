---
url: /es/mod/claw/cookbook-5.md
---

# Conectar Telegram con el agente de IA

`x telegram` da acceso a los bots de Telegram. Con `x claw` puedes interactuar con los agentes de IA directamente desde Telegram.

## Crear un bot de Telegram

1. Añade el canal [BotFather](https://t.me/botfather)

2. Envía el comando /newbot y sigue las indicaciones para fijar el nombre y el nombre de usuario del bot (debe terminar en "bot").
- Tras crearlo correctamente, BotFather te dará un API Token. Cópialo y guárdalo.

![BotFather](/es/image/mod/openclaw.5_1.webp)

## Configuración inicial

Configura el token:

```bash
x telegram init
```

## Arrancar el servicio

```bash
x telegram bot service start
```

El servicio se ejecuta en segundo plano.

## Arrancar Claw

```bash
x claw start
```

## Empezar a usarlo

Envía un mensaje al bot en Telegram. `x claw` lo recibe, lo procesa y responde automáticamente a través de Claude Code.
