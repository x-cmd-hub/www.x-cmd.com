---
url: /es/mod/feishu.md
---
# x feishu

Enviar mensajes de Feishu usando x feishu.


::: tip Bot de webhook (x feishu bot)
Caso de uso: notificaciones unidireccionales a grupos, por ejemplo, notificaciones de compilaciones de CI/CD (GitHub Actions), alertas de supervisión de servidores

Configuración: https://x-cmd.com/mod/feishu/cookbook-1
:::

::: tip Bot inteligente (x feishu abot)
Caso de uso: enviar y recibir mensajes mediante un servicio de escucha en segundo plano, por ejemplo, integrarlo con x claw como asistente privado de IA

La configuración inicial requiere app_id y app_secret (de la creación de la aplicación en la plataforma abierta de Feishu)

Comando de configuración: x feishu --cfg app_id=&lt;id&gt; app_secret=&lt;secret&gt;

Guía de configuración: https://open.feishu.cn/document/develop-an-echo-bot/introduction
:::

::: tip Hay dos modos de escucha:
1. --admin — Modo de chat privado (predeterminado),

   escucha los chats privados entre el creador del bot y el bot

   El primer arranque requiere configurar owner chat_id

   Comando de configuración: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Modo de chat de grupo

   Sin chat_id: obtiene automáticamente toda la lista de grupos y escucha cada grupo

   Con chat_id: escucha el grupo especificado
:::

::: tip
Cómo obtener el chat_id: página -&gt; Ajustes de la esquina superior derecha -&gt; Abajo para encontrarlo
:::

::: tip Integrar el bot inteligente de Feishu con claw como asistente privado de IA:
1. Configure app_id, app_secret y owner chat_id
2. Inicie el servicio de escucha en segundo plano de Feishu: x feishu abot service start
3. Inicie x claw para integrarlo con Feishu: x claw start --feishu
:::


## Ejemplos

Inicializar la configuración en modo interactivo

```sh
x feishu init
```

Enviar mensajes de tipo texto al grupo de Feishu

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

Enviar mensajes de texto con el bot inteligente

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Iniciar el servicio de escucha del bot inteligente (modo chat privado)

```sh
x feishu abot service start
```

Iniciar en modo chat de grupo y escuchar todos los grupos

```sh
x feishu abot service start --group
```

Iniciar en modo chat de grupo y escuchar los mensajes del grupo especificado

```sh
x feishu abot service start --group <chat_id>
```

Detener el servicio de escucha (modo chat privado)

```sh
x feishu abot service stop
```

Detener el servicio de escucha en modo chat de grupo

```sh
x feishu abot service stop --group
```

Reiniciar el servicio de escucha (modo de chat privado)

```sh
x feishu abot service restart
```

Comprobar el estado del servicio de escucha (modo chat privado)

```sh
x feishu abot service status
```

Ver los registros del servicio para el chat especificado

```sh
x feishu abot service log <chat_id>
```

Iniciar el modo REPL interactivo, ejecutar los mensajes como comandos y devolver la salida

```sh
x feishu react --runner repl
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x feishu send](/es/mod/feishu/send.md) | Enviar mensajes con el bot de grupo de Feishu (webhook) (equivalente a `x feishu bot send`) |
| [x feishu bot](/es/mod/feishu/bot.md) | Enviar mensajes con el bot de grupo de Feishu (webhook) |
| [x feishu abot](/es/mod/feishu/abot.md) | Enviar mensajes y gestionar el servicio de escucha con el bot inteligente de Feishu |
| [x feishu listen](/es/mod/feishu/listen.md) | Escucha de sondeo largo para mensajes de Feishu |
| [x feishu group](/es/mod/feishu/group.md) | Listar los grupos de Feishu, obtener información del grupo y de los miembros |
| [x feishu parse](/es/mod/feishu/parse.md) | Analizar los mensajes de Feishu y descargar automáticamente los archivos multimedia |
| [x feishu react](/es/mod/feishu/react.md) | Escuchar mensajes de Feishu y responder automáticamente según el modo indicado |
| [x feishu init](/es/mod/feishu/init.md) | Inicializa la configuración usando el modo interactivo |
| [x feishu login](/es/mod/feishu/login.md) | Iniciar sesión para crear un bot de Feishu escaneando un código QR |
| [x feishu --cur](/es/mod/feishu/--cur.md) | Gestión de los valores predeterminados de la sesión actual |
| [x feishu --cfg](/es/mod/feishu/--cfg.md) | Gestionar la configuración de Feishu |
