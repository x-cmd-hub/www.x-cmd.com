---
url: /es/mod/openclaw/cookbook-8.md
---

# Configurar el robot de WxWork

::: danger ⚠️ Advertencia de seguridad
OpenClaw (antes Clawdbot) y las funciones relacionadas con el agente pueden presentar ciertos riesgos.<br>Para evitar que los agentes se salgan del control o se ejecuten sin parar, X-CMD ofrece una herramienta de "último recurso" llamada [`x gram`](https://x-cmd.com/mod/gram).

Esta herramienta sirve como un "freno de emergencia" que puede:
- Interrupción forzada: termina de inmediato todos los procesos del agente relacionados;
- Preservación de datos: archiva los datos de memoria del agente;
- Limpieza exhaustiva: elimina el directorio de ejecución original y descarta cualquier riesgo de recuperación automática.

Lecturas relacionadas: [[0201] ¡NO uses clawdbot openclaw como root! x-cmd publica 0.7.15, un comando para matar todos los agentes en marcha](https://x-cmd.com/blog/260201)
:::

Este tutorial te lleva paso a paso desde cero: montar OpenClaw, usar el plugin `@wecom/wecom-openclaw-plugin` para conectar WxWork con OpenClaw y así darle órdenes directamente desde WxWork.

## (Paso 1) Crear un robot inteligente de WxWork

1. En el cliente de WxWork, haz clic en "Workbench" - "Smart Robot", luego en "Create Robot" - "Manual Creation", y elige el modo API para crearlo

![Crear un robot](/es/image/mod/openclaw.8_1.webp)
![Elegir el modo API para crear](/es/image/mod/openclaw.8_2.webp)

2. Elige la creación en modo "Long Connection", obtén el **Bot ID** y el **Secret**, y guárdalos para usarlos más tarde

![Elegir Long Connection y obtener las credenciales](/es/image/mod/openclaw.8_3.webp)

## (Paso 2) Instalar y configurar OpenClaw

La mayoría ya tiene OpenClaw instalado y configurado, así que no lo repetimos aquí. Si aún no lo has instalado o configurado, sigue las instrucciones del enlace de abajo:

- [Configuración inicial](/es/mod/openclaw/cookbook-2.md)

## (Paso 3) Añadir el canal de WxWork

Configura el Bot ID y el Secret que has obtenido

```bash
x qywx init
```

![Configurar el robot](/es/image/mod/openclaw.8_4.webp)


Conéctate a WxWork

```bash
x openclaw --setup qywx
```

![Conectando con WxWork](/es/image/mod/openclaw.8_5.webp)


Envía un mensaje a tu robot y recibirás una clave de configuración. Después empareja el robot con el siguiente comando:

```bash
x openclaw pairing approve wecom <pairing code>
```

![Confirmación de emparejamiento correcto](/es/image/mod/openclaw.8_6.webp)

Tras el emparejamiento, ya puedes chatear con tu langosta

![Chateando con la langosta](/es/image/mod/openclaw.8_7.webp)
