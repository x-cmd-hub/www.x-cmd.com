---
url: /es/mod/claw/cookbook-3.md
---

# Conectar con los chats de grupo de Feishu

Esta guía te ayuda a configurar y arrancar rápido la monitorización de los chats de grupo de Feishu. Sigue los pasos de abajo para conectar el bot a un grupo de Feishu y elige entre **comandos por chat privado** o **comandos de terminal** para controlar la monitorización, según prefieras.

## Requisitos previos

Antes de empezar la monitorización de los chats de grupo, asegúrate de que se cumplen estos requisitos:

- **El bot está añadido al chat de grupo**: primero añade el bot al grupo de Feishu que quieras monitorizar
- **La app tiene el permiso "Recibir todos los mensajes del grupo"**: solicita el permiso de app `im:message.group_msg` en la [Feishu Developer Console](https://open.feishu.cn/app)

![feishu scope](/es/image/mod/claw.2_2.webp)

Una vez listos los requisitos, puedes elegir uno de los dos métodos de abajo:

## Activar la monitorización de grupos por chat privado

> 💡 **Requisito para este método**: x claw debe estar ejecutándose en segundo plano y conectado al menos a una plataforma de IM; el canal de chat privado no está limitado a Feishu. Puedes enviar el comando por el chat privado de **WeChat / Feishu / Telegram / WeChat Work** para activar la monitorización de grupos de Feishu. Guías de configuración: [WeChat](/es/mod/claw/cookbook-1.md) · [Feishu](/es/mod/claw/cookbook-2.md) · [WeChat Work](/es/mod/claw/cookbook-4.md) · [Telegram](/es/mod/claw/cookbook-5.md).

Basta con enviarle un comando por chat privado y abrirá el canal en segundo plano:

- **Activar la monitorización de un grupo concreto**: dile `"Help me enable monitoring for [Dev Tech Group]"`
- **Activar la monitorización de todos los grupos**: dile `"Enable monitoring for all my Feishu groups"`

## Gestionar las conexiones de los chats de grupo desde la terminal

Si prefieres un control preciso desde la terminal local o del servidor, sigue estos pasos:

### Paso 1: Conectar los chats de grupo

Según lo que necesites, elige el comando correspondiente:

- **Conectar un chat de grupo concreto**:

```bash
# 1. Obtén el ID del grupo (empieza por oc_)
x feishu group ls
# 2. Sustituye el ID de abajo por el que acabas de encontrar y ejecuta
x claw connect feishu:oc_xxx
```

- **Conectar todos los chats de grupo**:

```bash
x claw connect feishu:groups

```

### Paso 2: Arrancar o comprobar el servicio

- **Si `x claw` todavía no se está ejecutando**, ejecuta: `x claw start`
- **Si `x claw` ya se está ejecutando**: no hace falta reiniciarlo: ve directamente al grupo de Feishu y prueba la respuesta del bot.

## FAQ

### Q: ¿Por qué a veces la IA tarda en responder?

Es porque x feishu usa un mecanismo de **sondeo adaptativo**. Para no chocar con los límites de llamadas de la API de Feishu y optimizar el uso de recursos, x feishu ajusta dinámicamente el intervalo de sondeo de mensajes según la actividad reciente de cada grupo:

| Actividad del grupo | Tiempo desde el último mensaje | Intervalo de sondeo |
| --- | --- | --- |
| Activo | Dentro de 1 minuto | 2 segundos |
| Normal | Dentro de 5 minutos | 10 segundos |
| Inactivo | Más de 5 minutos | 30 segundos |
