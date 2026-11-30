---
url: /es/mod/openclaw/cookbook-4.md
---

# 🚀 Inicio rápido: usar OpenClaw en WhatsApp

::: danger ⚠️ Aviso de seguridad
OpenClaw (antes Clawdbot) y sus capacidades relacionadas con los agentes pueden arrastrar riesgos inherentes.<br>
Para evitar que los agentes se salgan de control o sigan funcionando de forma inesperada, X-CMD ofrece una herramienta de "fail-safe": [`x gram`](https://x-cmd.com/mod/gram).

Esta herramienta actúa como un "freno de emergencia" y es capaz de lo siguiente:
- Terminación forzada: mata de inmediato todos los procesos de agente relacionados;
- Conservación de datos: archiva los datos de memoria del agente;
- Limpieza profunda: elimina el directorio de ejecución original para eliminar el riesgo de recuperación automática.

Lectura relacionada: [[0201] ¡No ejecutes OpenClaw como root! X-CMD v0.7.15 publicado: mata todos los Agents en marcha con un solo comando](https://x-cmd.com/blog/260201)
:::

¿Quieres un asistente de IA siempre activo en WhatsApp? Ya sea porque te ayude a escribir código, traducir documentos o simplemente charlar, **OpenClaw** (antes Clawdbot) integra sin esfuerzo las capacidades de los grandes modelos en tu teléfono mediante el protocolo de WhatsApp Web.

Este tutorial te lleva directamente a la práctica, saltándote la teoría engorrosa.

## 🛠️ Paso uno: instalar clawdbot/openclaw

Para usar mejor clawdbot/openclaw, creamos el módulo openclaw. Los usuarios pueden instalarlo y usarlo con una sola orden:

```bash
x openclaw --install
```

Ten en cuenta que esta orden, además de instalar openclaw, instala también las herramientas de línea de comandos habituales que necesita para ejecutarse, como las de envío y recepción, etc. Además, si estás en macOS, también usará brew para instalar las herramientas específicas de macOS.

> Si no tienes brew, puedes ejecutar `x i brew` para instalarlo rápidamente.

---

## Configura con el asistente oficial

```bash
x openclaw onboard
```

### 1. Elige el modo de configuración

Tras arrancar, lee y acepta los términos, y verás dos opciones:

*   **Quickstart**: la opción recomendada. Te guía automáticamente por la configuración básica, que luego puedes modificar con `x openclaw configure`.
*   **Manual**: indicada para usuarios avanzados que quieran ajustar los detalles.

Aquí elegimos **Quickstart**.

### 2. Elige tu modelo de IA

Según el estado de tu cuenta de API, selecciona el proveedor correspondiente (OpenAI, Gemini, Claude, Kimi, etc.) y la versión concreta del modelo.

![Configure Model](/es/image/mod/openclaw.2_1.webp)

### 3. Conecta WhatsApp (escanea el código QR para iniciar sesión)

Tras elegir WhatsApp en este paso, el terminal mostrará un código QR. Abre WhatsApp en tu teléfono -> **Ajustes** -> **Dispositivos vinculados** -> **Vincular un dispositivo** y escanea el código QR del terminal.
Si el escaneo va bien, el terminal mostrará `WhatsApp logged in`.

![Configure Model](/es/image/mod/openclaw.5_2.webp)

### 4. Configura skills y hooks

Durante el proceso del asistente, el sistema te preguntará si quieres configurar las "skills" predefinidas.

*   **Instalación de skills**: puedes confirmar la instalación directamente. El asistente suele preguntar qué gestor de paquetes quieres usar; si tienes Node.js instalado, elige **npm**.
*   **Selección de funciones**: puedes elegir tus skills favoritas según su descripción, o saltarlas (siempre puedes instalarlas más tarde en una conversación).

![Configure Skills](/es/image/mod/openclaw.2_2.webp)

Por último, el asistente te preguntará si quieres activar los tres plugins importantes siguientes; se recomienda activar los tres:

*   **`boot-md` (Boot Guide)**: carga automáticamente un texto Markdown cada vez que arranca el bot. Aquí puedes escribir reglas propias, preferencias o el contexto del proyecto.
*   **`command-logger` (Command Log)**: registra las operaciones importantes que haces en la terminal. Es muy útil para depurar y revisar más adelante.
*   **`session-memory` (Session Memory)**: guarda el estado de la conversación, de modo que el bot puede "recordar" el contexto anterior tras reiniciar.

## Arrancar el gateway

Tras la configuración, ejecuta el siguiente comando para arrancar el servicio:

```bash
x openclaw gateway
```

![Start Gateway](/es/image/mod/openclaw.2_3.webp)

Si tu sistema es Linux y no tiene systemd instalado, puedes ejecutar el siguiente comando para arrancar el servicio:

```bash
x openclaw start
```

Una vez arrancado, ya puedes chatear con tu asistente de IA en WhatsApp.

![Connect test](/es/image/mod/openclaw.4_1.webp)

---

## ❓ Preguntas frecuentes (FAQ)

| Pregunta | Solución |
| :------- | :------- |
| **¿El código QR muestra caracteres ilegibles?** | Prueba a agrandar la ventana del terminal, o cambia a un terminal compatible con UTF-8 (por ejemplo, iTerm2 o VS Code Terminal). |
| **¿Se corta la conexión a menudo?** | Asegúrate de que el dispositivo que ejecuta OpenClaw no entre en modo de suspensión y tenga una conexión de red estable. |
| **¿El bot no responde?** | Revisa los logs de `x openclaw serve`. Si es un chat de grupo, por defecto tienes que **mencionar al bot** con @ para que responda. |
