---
url: /es/mod/openclaw/cookbook-2.md
---

# Configuración 1: Empieza conectando un modelo de lenguaje grande y usando la página de administración

::: danger ⚠️ Aviso de seguridad
OpenClaw (antes Clawdbot) y sus capacidades relacionadas con los agentes pueden arrastrar riesgos inherentes.<br>
Para evitar que los agentes se salgan de control o sigan funcionando de forma inesperada, X-CMD ofrece una herramienta de "fail-safe": [`x gram`](https://x-cmd.com/mod/gram).

Esta herramienta actúa como un "freno de emergencia" y es capaz de lo siguiente:
- Terminación forzada: mata de inmediato todos los procesos de agente relacionados;
- Conservación de datos: archiva los datos de memoria del agente;
- Limpieza profunda: elimina el directorio de ejecución original para eliminar el riesgo de recuperación automática.

Lectura relacionada: [[0201] ¡No ejecutes OpenClaw como root! X-CMD v0.7.15 publicado: mata todos los Agents en marcha con un solo comando](https://x-cmd.com/blog/260201)
:::

La configuración no es difícil, solo requiere algo de paciencia ~ Para que el proceso completo sea más sistemático y fácil de entender, hemos dividido la configuración en dos secciones principales:

1. Para conectarte al cerebro de la IA, tienes que configurar la autenticación de acceso a los modelos de lenguaje grandes.
2. Para recibir información de las apps sociales, tienes que configurar el inicio de sesión de cada app social.

Nuestro tutorial te llevará primero por el paso 1, porque cuando lo termines podrás enviar mensajes de prueba rápidamente desde la terminal o la interfaz web, alcanzando el primer hito, y luego integrar las apps sociales.

Ten en cuenta que el segundo paso, algo más complejo, no es estrictamente necesario -- si tienes tu propio servidor y envías mensajes directamente desde la página de administración.
<!--

## Configurar las API KEY de openai, claude, gemini

```bash
x openclaw setup --openai <key>
x openclaw setup --gemini <key>
x openclaw setup --glm <key>
x openclaw setup --kimi <key>
``` -->

## Usa el asistente oficial para la configuración

```bash
x openclaw onboard
```

### 1. Elige el modo de configuración

Tras arrancar, lee y acepta los términos, y verás dos opciones:

*   **Quickstart**: la opción recomendada. Te guía automáticamente por la configuración básica, que luego puedes modificar con `x openclaw configure`.
*   **Manual**: indicada para usuarios avanzados que quieran ajustar elementos concretos.

Aquí elegimos **Quickstart**.

### 2. Elige tu modelo de IA

Según el estado de tu cuenta de API, selecciona el proveedor correspondiente (OpenAI, Gemini, Claude, Kimi, etc.) y el tipo de modelo concreto.

![Configure Model](/es/image/mod/openclaw.2_1.webp)

### 3. Omite la configuración de apps sociales (opcional)

El asistente te preguntará si quieres configurar apps sociales. Para poner el proceso en marcha rápido, podemos **omitir** este paso por ahora y priorizar que la interfaz web funcione.

![Social Software Configuration](/es/image/mod/openclaw.6_5.webp)

### 4. Configura skills y hooks

Durante el proceso del asistente, el sistema te preguntará si quieres configurar las "skills" predefinidas.

*   **Instalación de skills**: puedes confirmar la instalación directamente. El asistente suele preguntar qué gestor de paquetes quieres usar; si tienes Node.js instalado, elige **npm**.
*   **Selección de funciones**: puedes elegir tus skills favoritas según su descripción, o saltarlas directamente (siempre puedes instalarlas más tarde en una conversación).

![Configure Skills](/es/image/mod/openclaw.2_2.webp)

Finalmente el asistente te preguntará si quieres activar los tres plugins importantes siguientes. Se recomienda activar los tres:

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

¡Ya has alcanzado el primer hito! Abre el navegador y visita http://127.0.0.1:18789/chat. Ya puedes empezar a trabajar con tu asistente de IA en la página web.

## Protege tu servidor con SSL

Si estás en un servidor independiente y tienes tu propio dominio, puedes usar certbot para firmar un certificado SSL y proteger tu servidor.

```bash
# Instalar certbot
x env use certbot
certbot
```
