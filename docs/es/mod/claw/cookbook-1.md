---
url: /es/mod/claw/cookbook-1.md
---

# Claude Code en tu WeChat: deja que la IA trabaje por ti a cualquier hora

Comparado con openclaw, `x claw` tiene tres ventajas importantes:

- **Ligero y eficiente**: Escrito en bash puro, ocupa poco y no necesita dependencias: se despliega rápido en servidores y contenedores
- **Seguro y protegido**: No expone puertos de red ni hace falta configurar el firewall, así que se eliminan los riesgos de seguridad que vienen del código fuente
- **Compatible con las suscripciones oficiales**: Usa Claude Code, Gemini CLI, Codex y otros planes oficiales de forma segura, sin arriesgarte a que te baneen la cuenta

## Inicio rápido

### Paso 1: Conectar con WeChat

```bash
x weixin login
```

![Inicio de sesión en WeChat](/es/image/mod/claw.1_2.webp)

Aparecerá un código QR: escanéalo con WeChat para conectarte.

### Paso 2: Arrancar Claw

```bash
x claw start
```

### Paso 3: Empezar a usarlo

Basta con enviar un mensaje a Claude Code en WeChat: `x claw` lo recibe, lo procesa y responde automáticamente.

![Ejecución](/es/image/mod/claw.1_3.webp)

## FAQ

### Q: ¿Qué pasa si el servicio se interrumpe de forma inesperada?

`x claw` incluye un mecanismo de reconexión automática: cuando el servicio se recupera, retoma los mensajes perdidos sin perder ningún dato.

### Q: ¿Cómo veo el registro de trabajo de la IA?

`x claw` guarda cada conversación y cada resultado de trabajo como archivos Markdown en el directorio `memory/` de tu espacio de trabajo local: puedes consultar el historial cuando quieras.

### Q: ¿Usar Claude Code u otras suscripciones oficiales puede hacer que me baneen la cuenta?

No. `x claw` invoca comandos oficiales instalados en tu máquina, como Claude Code, Gemini CLI, Codex y otros, para ejecutar las tareas: es un uso normal de esas herramientas oficiales y no incumple los términos de la suscripción.

### Q: ¿Cómo configuro Claude Code para usar otros modelos?

Si quieres que Claude Code use **DeepSeek V4** u otros modelos, consulta la [guía de integración](/es/mod/claude/cookbook-5.md).

### Q: ¿Cómo cambio a Codex o Kimi CLI como motor de agente?

Ejecuta el comando de configuración interactivo:

```bash
x agent init
```

Sigue las indicaciones para elegir el motor que quieras y completa el cambio.
