---
url: /es/mod/openclaw/cookbook-6.md
---

# Configurar el bot de Feishu

::: danger ⚠️ Advertencia de seguridad
OpenClaw (antes Clawdbot) y sus funciones relacionadas con el agente pueden traer riesgos inherentes.<br>
Para evitar que los agentes se salgan del control o sigan ejecutándose sin parar, X-CMD ofrece una herramienta de "último recurso": [`x gram`](https://x-cmd.com/mod/gram).

Esta herramienta actúa como un "freno de emergencia" y puede:
- Terminación forzada: mata de inmediato todos los procesos del agente relacionados;
- Preservación de datos: archiva los datos de memoria del agente;
- Limpieza profunda: elimina el directorio de ejecución original para descartar cualquier riesgo de recuperación automática.

Lecturas relacionadas: [[0201] ¡No ejecutes OpenClaw como root! X-CMD v0.7.15 publicado: mata todos los agentes en marcha con un solo comando](https://x-cmd.com/blog/260201)
:::

Este tutorial te lleva paso a paso desde cero: montar un entorno de OpenClaw, integrar el plugin `@m1heng-clawd/feishu` para conectar Feishu con OpenClaw y así controlarlo directamente desde Feishu.

## (Paso 1) Crear un bot de Feishu

1. Entra en la Feishu Developer Console

https://open.feishu.cn/document/develop-an-echo-bot/introduction

2. Crea y publica una aplicación de bot

![Crear una aplicación de bot](/es/image/mod/openclaw.6_1.webp)

3. Abre la aplicación para obtener el AppID y el App Secret

![Obtener el AppID y el App Secret](/es/image/mod/openclaw.6_2.webp)

4. Anota el AppID y el App Secret para usarlos más tarde

![Anotar el AppID y el App Secret](/es/image/mod/openclaw.6_3.webp)

## (Paso 2) Instalar y configurar OpenClaw

```bash
x openclaw --install
```

Entra en la configuración interactiva de inicialización de OpenClaw

```bash
openclaw onboard
```

Configura solo el modelo de IA que vas a usar

![Configuración de inicialización](/es/image/mod/openclaw.6_4.webp)

Para el canal de chat, elige «Skip for now» («omitir por ahora»)

![Seleccionar el canal de chat](/es/image/mod/openclaw.6_5.webp)

Añade las demás configuraciones que necesites.

Cuando termines la configuración inicial, ve a la interfaz de chat web y envía un mensaje para comprobar que el modelo de IA funciona correctamente.

![Configuración inicial completada, entrar en la Web UI](/es/image/mod/openclaw.6_6.webp)

PS: Si no aparece la ventana de selección de arriba, es que el servicio no arrancó. Puedes ejecutar el siguiente comando para arrancarlo a mano y ver los registros:

```bash
openclaw gateway --port 18789 --verbose
```

Envía un mensaje en la terminal o en la web para comprobar que el modelo de IA configurado funciona correctamente.

![Enviar un mensaje para probar que el modelo de IA funciona correctamente](/es/image/mod/openclaw.6_7.webp)

## (Paso 3) Instalar el plugin `@m1heng-clawd/feishu` y añadir el canal de Feishu

```bash
openclaw plugins install @m1heng-clawd/feishu
```

Configura el AppID y el App Secret que has obtenido

```bash
openclaw config set channels.feishu.appId "cli_xxxxx"
openclaw config set channels.feishu.appSecret "your_app_secret"
openclaw config set channels.feishu.enabled true
```

![Configurar los parámetros del bot de Feishu](/es/image/mod/openclaw.6_8.webp)

Reinicia para aplicar los cambios

```bash
openclaw gateway restart
```

Busca la aplicación de bot en Feishu y empieza un chat

![Buscar la aplicación de bot en Feishu y empezar un chat](/es/image/mod/openclaw.6_9.webp)

![Empezar un chat](/es/image/mod/openclaw.6_10.webp)

Por último, estos son algunos comandos habituales:

```bash
openclaw gateway                 # Iniciar el servicio
openclaw gateway stop            # Detener el servicio
openclaw gateway restart         # Reiniciar el servicio
```
