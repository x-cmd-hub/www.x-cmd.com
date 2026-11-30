---
url: /es/mod/openclaw/cookbook-5.md
---

# Configurar el bot de Telegram

::: danger ⚠️ Advertencia de seguridad
OpenClaw (antes Clawdbot) y sus funciones relacionadas con el agente pueden traer riesgos inherentes.<br>
Para evitar que los agentes se salgan del control o sigan ejecutándose sin parar, X-CMD ofrece una herramienta de "red de seguridad": [`x gram`](https://x-cmd.com/mod/gram).

Esta herramienta actúa como un "freno de emergencia" y puede:
- Terminación forzada: mata de inmediato todos los procesos del agente relacionados;
- Preservación de datos: archiva los datos de memoria del agente;
- Limpieza profunda: elimina el directorio de ejecución original para descartar cualquier riesgo de recuperación automática.

Lecturas relacionadas: [[0201] ¡No ejecutes OpenClaw como root! X-CMD v0.7.15 publicado: mata todos los agentes en marcha con un solo comando](https://x-cmd.com/blog/260201)
:::

Este tutorial te lleva paso a paso desde cero: montar un entorno de openclaw y vincular un bot de Telegram como punto de entrada del chat.

## (Paso 1) Crear un bot de Telegram

1. Añade el canal [BotFather](https://t.me/botfather)

2. Envía el comando /newbot y sigue las indicaciones para fijar el nombre y el nombre de usuario del bot (debe terminar en «bot»).
- Tras crearlo correctamente, BotFather te dará un API Token. Cópialo y guárdalo.

![BotFather](/es/image/mod/openclaw.5_1.webp)

## (Paso 2) Instalar y configurar openclaw

```bash
x openclaw --install
```

Entra en la configuración interactiva de inicialización de openclaw

```bash
x openclaw onboard
```

Configura solo el modelo de IA que vas a usar

![Configuración de inicialización](/es/image/mod/openclaw.6_4.webp)

Elige «Telegram» como canal de chat e introduce el token del bot de Telegram.

![Seleccionar el canal de chat Telegram](/es/image/mod/openclaw.5_2.webp)

Añade las demás configuraciones que necesites.

Cuando termines la configuración inicial, ve a la interfaz de chat web y envía un mensaje para comprobar que el modelo de IA funciona correctamente.

![Configuración inicial completada, entrar en la Web UI](/es/image/mod/openclaw.6_6.webp)

PS: Si no aparece la ventana de selección de arriba, es que el servicio no arrancó. Puedes ejecutar los siguientes comandos para arrancarlo a mano y ver los registros.

```bash
# Si no arranca con normalidad, ejecuta el siguiente comando
x openclaw gateway --port 18789 --verbose # Cerrar la terminal también detiene el servicio

# Arranca el servicio en segundo plano
x openclaw gateway --port 18789 --verbose & # Cerrar la terminal mantiene el servicio en marcha
```

Envía un mensaje en la terminal o en la web para comprobar que el modelo de IA configurado funciona correctamente.

![Enviar un mensaje para probar que el modelo de IA funciona correctamente](/es/image/mod/openclaw.6_7.webp)

## Emparejar el bot de Telegram con openclaw

- Por defecto, el bot de openclaw no es un bot público. Hay que emparejarlo mediante mensajes antes de poder usarlo con normalidad.
1. Envía /start en el chat del bot de Telegram. El bot te devolverá un código de emparejamiento. Ejecuta el siguiente comando según lo que te indique.
```bash
openclaw pairing approve telegram <code>
```
![Código de emparejamiento de Telegram](/es/image/mod/openclaw.5_3.webp)

![Resultado del emparejamiento de openclaw](/es/image/mod/openclaw.5_4.webp)

2. Con esto se han completado todos los pasos. Ya puedes empezar a hablar con el bot de IA.

![Empezar a chatear](/es/image/mod/openclaw.5_5.webp)


Por último, estos son algunos comandos habituales:

```bash
openclaw gateway                 # Iniciar el servicio
openclaw gateway stop            # Detener el servicio
openclaw gateway restart         # Reiniciar el servicio
```
