---
url: /es/mod/claw/cookbook-2.md
---

# Conectar un agente de IA con Feishu

Cuando integras IA con Feishu, muchos desarrolladores se topan con un problema habitual: las soluciones existentes (como openclaw) suelen obligarte a atar los mensajes a su motor de agente integrado. Pero si tu flujo de trabajo depende en gran medida de motores locales como Claude Code, Cursor o Codex, esa unión forzada se convierte en una limitación.

La cadena de herramientas `x claw` + `x feishu` que ofrece **`x-cmd`** resuelve ese problema: tú decides cómo recibes los mensajes de Feishu y qué motor de IA (Claude / Codex / Kimi / Gemini) los procesa — **tienes el control total**.

## Conectar con el chat privado de Feishu

Los siguientes pasos integran al agente de IA con el chat privado de Feishu y convierten el agente en tu asistente personal: chatea con él directamente en Feishu y pídele ayuda cuando quieras.

### Paso 1: Iniciar sesión en Feishu y configurar el bot

Ejecuta el siguiente comando y escanea el código QR para iniciar sesión en Feishu:

```bash
x feishu login
```

<img src="/image/mod/claw.2_1.webp" alt="feishu login" style="max-width: 400px; width: 100%;" />

Después de escanear el código QR con la app de Feishu, se te preguntará qué quieres hacer:

- **Seleccionar un bot existente**: Si ya habías creado un bot de Feishu, puedes elegirlo directamente
- **Crear un bot nuevo**: Elige esta opción la primera vez; el sistema creará automáticamente un bot de Feishu

Tras iniciar sesión correctamente, las credenciales del bot (app_id y app_secret) se guardan solas, y el bot te envía un mensaje para que obtengas el id del chat privado (necesario para arrancar el servicio de escucha del chat privado).

### Paso 2: Configurar el agente de IA

Ejecuta el comando de configuración interactivo y elige la herramienta de agente que quieras usar:

```bash
x agent init
```

- **Configuración existente**: Si ya habías configurado Claude Code o Codex, puedes elegirlo directamente de la lista
- **Configuración inicial**: La primera vez, tomando como ejemplo "Claude Code + Minimax", solo tienes que seleccionar `claude-minimax` en la interfaz TUI que lanza x-cmd, introducir tu API Key y pulsar Enter para completar la configuración en un momento

### Paso 3: Conectar con Feishu

Una vez completada la configuración anterior, arranca el servicio `claw` con el siguiente comando para conectar los mensajes de Feishu con el agente de IA que hayas elegido:

```bash
x claw start --feishu
```

Tras conectarte correctamente, ya puedes chatear con él directamente en tu ventana de chat privado de Feishu y convertirlo en tu asistente personal para las tareas del día a día.

## FAQ

### Q: ¿Por qué a veces la IA tarda en responder?

Es porque x feishu usa un mecanismo de **sondeo adaptativo**. Para no chocar con los límites de llamadas de la API de Feishu y optimizar el uso de recursos, x feishu ajusta dinámicamente el intervalo de sondeo de mensajes según la actividad reciente de cada grupo:

| Actividad del grupo | Tiempo desde el último mensaje | Intervalo de sondeo |
| --- | --- | --- |
| Activo | Dentro de 1 minuto | 2 segundos |
| Normal | Dentro de 5 minutos | 10 segundos |
| Inactivo | Más de 5 minutos | 30 segundos |
