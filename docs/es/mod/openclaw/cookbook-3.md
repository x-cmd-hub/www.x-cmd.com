---
url: /es/mod/openclaw/cookbook-3.md
---

# Configuración 2: Conecta tu OpenClaw a las apps sociales 🦞

::: danger ⚠️ Alerta de seguridad
OpenClaw (antes Clawdbot) y las funciones relacionadas con agentes pueden acarrear ciertos riesgos.<br>Para evitar que los agentes se salgan de control o se ejecuten sin parar, X-CMD ofrece la herramienta de "último recurso" [`x gram`](https://x-cmd.com/mod/gram).

Esta herramienta puede actuar como un "freno de emergencia" y realizar las siguientes operaciones:
- Apagado forzado: termina de inmediato todos los procesos de agente relacionados;
- Conservación de datos: archiva los datos de memoria del agente;
- Limpieza exhaustiva: borra el directorio de ejecución original, eliminando el riesgo de recuperación automática.

Lectura relacionada: [[0201] ¡No uses clawdbot openclaw como root! x-cmd 0.7.15, un comando para matar todos los Agents en marcha](https://x-cmd.com/blog/260201)
:::

Enhorabuena, has llegado al último paso de la configuración. Este sí que requiere algo de paciencia.

El núcleo de OpenClaw es un **Gateway**. Cualquiera que sea el software al que te conectes, toda la información acaba convergiendo y se procesa en ese gateway.

Para empezar con facilidad, recomendamos primero WhatsApp y Telegram; si accedes desde China continental, entonces te recomendamos Feishu (Lark) y WeChat Work.

## 1. Guía para elegir plataforma social

Desde el punto de vista de la facilidad de uso y la riqueza de funciones, hemos hecho una comparativa horizontal de los canales más populares:

| App social | Dificultad de configuración | Servidor propio | Notas |
| --- | --- | --- | --- |
| **WhatsApp** | ⭐ (Escanear para usar) | No necesario | El método de configuración más sencillo -- Nota: No disponible en China continental |
| **Telegram** | ⭐⭐ (Requiere configurar el bot) | No necesario | Una vez configurado este bot, después podrás aprovechar muchas más formas de jugar con x-cmd y otros agentes, muy recomendable -- Nota: No disponible en China continental |
| **Discord** | ⭐⭐⭐ (Modo desarrollador) | No necesario | Requiere crear una aplicación de Discord, obtener un token de bot y configurarlo en consecuencia |
| **Feishu (Lark)** | ⭐⭐⭐ | No necesario | Requiere instalar plugins y configurar el backend. Es el mejor método de configuración en China continental, muy recomendable |
| **WeChat Work** | ⭐⭐⭐⭐ | **Necesario** | Requiere configuración del backend, que es más compleja |
| **iMessage** | ⭐⭐⭐ | No necesario | Nota: Necesitas dos cuentas de iMessage para completar la configuración |

![Create a bot application](/es/image/mod/openclaw.5_2.webp)

Hemos creado tutoriales para las apps más usadas:

- [Conectar con WhatsApp](/es/mod/openclaw/cookbook-4.md)
- [Conectar con Telegram](/es/mod/openclaw/cookbook-5.md)
- [Conectar con Feishu (Lark)](/es/mod/openclaw/cookbook-6.md)

Nuestros tutoriales se actualizan de forma continua. Puedes elegir el método que mejor te vaya. Más formas de conectar software se añadirán más adelante.

## 2. Conceptos clave: las "reglas no escritas" que debes conocer

Antes de empezar a configurar, entiende la siguiente lógica de diseño de OpenClaw:

### 🔒 Emparejamiento seguro

Para que tu bot no sea molestado por desconocidos, OpenClaw activa el **modo de emparejamiento** por defecto.

*   **Primer contacto**: Cuando envías un mensaje al bot por primera vez en un canal nuevo (por ejemplo, Telegram), te devolverá un código de emparejamiento.
*   **Confirmación de autorización**: Debes ejecutar `openclaw pairing approve <channel> <code>` en la máquina que hospeda OpenClaw para establecer la conexión.

![Secure Pairing](/es/image/mod/openclaw.5_4.webp)

### 🤖 Conversaciones independientes frente a aislamiento de chats de grupo

*   **Mensajes privados (DMs)**: Por defecto comparten la sesión `main` del agente.
*   **Chats de grupo (Groups)**: Cada grupo tiene su propio ID de sesión para evitar confusiones de contexto.
*   **Respuesta a menciones**: En los chats de grupo, OpenClaw normalmente necesita ser **mencionado** con @ para responder, así evita el spam.

## FAQ

### Q1: ¿Puedo elegir solo una app social?

No, puedes configurar varias apps sociales. OpenClaw llama canal a cada conexión con una app social distinta.

### Q2: ¿Por qué mi bot no me responde?

Revisa las cosas en este orden:

1.  **Ejecuta `openclaw doctor`**: Es la mejor herramienta de autodiagnóstico y encuentra la mayoría de los errores de configuración.
2.  **Comprueba el Intent**: Si es Discord, verifica que Message Content Intent esté activado.
3.  **Comprueba el emparejamiento**: Mira si la terminal está esperando que introduzcas `pairing approve`.

### Q3: ¿Puedo usarlo sin configurar apps sociales?

Sí, puedes enviar mensajes al bot directamente a través del backend de OpenClaw. Sin embargo, necesitas configurar una contraseña y, si está en una red pública o insegura, lo mejor es configurar SSL. Consulta la Configuración 1 para más detalles.
