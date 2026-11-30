---
url: /es/mod/weixin/cookbook-1.md
---

# x weixin - Integración con el ClawBot de WeChat

Para los desarrolladores, los momentos que más consumen la voluntad no son corregir bugs: es esperar.

Esperar a que un Agent termine una tarea, a que se complete una migración de base de datos de varios cientos de GB, a que termine de empaquetarse una build lentísima. Comprobar una y otra vez, con el miedo de que el proceso falle a mitad de camino.
Si además tienes varios experimentos en marcha, lo peor es saltar entre decenas de pestañas para revisar el progreso.

`x weixin` está pensado para Agents y flujos de trabajo automatizados. Cuando tus Agents o tus operaciones automatizadas terminan una tarea, puedes mandar directamente a tu WeChat los informes de ejecución, las gráficas generadas o incluso capturas de pantalla de excepciones.

![x weixin send](/es/image/mod/weixin_send.1.webp)

## Escenarios habituales

Cuando tu Claude Code, Codex u otros Agents terminen una tarea, mándate una notificación de WeChat: se acabó quedarte mirando la pantalla.

```bash
# Avisar cuando la tarea se complete con éxito
x weixin send --text "✅ Tarea completada"
```

Intégralo en tus pipelines de CI/CD para notificar despliegues de código y resultados de pruebas en tiempo real: la colaboración del equipo fluye mejor.

```bash
# Avisar cuando el despliegue se complete con éxito
x weixin send --text "🚀 Proyecto desplegado correctamente, versión: v1.2.3"
```

## Configuración inicial

Antes de usar `x weixin` tienes que autorizar la cuenta del bot.
Ejecuta el siguiente comando y escanea el código QR con WeChat.

```sh
x weixin login
```

Tras iniciar sesión correctamente, las credenciales se guardan localmente: no hace falta volver a iniciar sesión en los usos siguientes.

![x weixin login](/es/image/mod/weixin_login.webp)

## Enviar mensajes multimedia

Más allá del texto, `x weixin` permite enviar imágenes, archivos y vídeos.

```bash
x weixin send --image ./assets/logo.png
x weixin send --file ./reports/weekly_summary.pdf
x weixin send --video ./demo/video.mp4
```

## Escucha de mensajes: habilita interacciones automáticas

`x weixin` también implementa la escucha de mensajes. Mediante long polling puedes recibir en tiempo real los mensajes enviados al bot, lo que permite todo tipo de interacciones automatizadas.

```sh
x weixin listen poll
```

Una vez que inicias la escucha, el bot vigila continuamente los mensajes entrantes. A partir de su contenido puedes escribir scripts que implementen respuestas automáticas, disparen otras operaciones y mucho más.

![x weixin send](/es/image/mod/weixin_send.2.webp)

## Explora más

`x weixin` ofrece además otras funciones útiles:

::::ul
:::li Gestión de la configuración (`--cfg`)
Administra la configuración del bot, incluidos los tokens, los parámetros por defecto y más
:::

:::li Gestión de perfiles (`--cur`)
Crea perfiles de configuración separados para distintos casos de uso
:::

:::li Envío rápido (`send`)
`x weixin send` es la forma abreviada de `x weixin bot send`
:::
::::
