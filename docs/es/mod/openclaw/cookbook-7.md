---
url: /es/mod/openclaw/cookbook-7.md
---

## 🛠️ Inicio rápido: monta tu asistente de IA privado

::: danger ⚠️ Advertencia de seguridad
OpenClaw (antes Clawdbot) y sus funciones relacionadas con el agente pueden presentar ciertos riesgos.<br>Para evitar que los agentes se salgan del control o sigan ejecutándose de forma continua, X-CMD ofrece la herramienta de "último recurso" [`x gram`](https://x-cmd.com/mod/gram).

Esta herramienta puede actuar como un "freno de emergencia" y realizar las siguientes operaciones:
- Apagado forzado: termina de inmediato todos los procesos del agente relacionados;
- Preservación de datos: archiva los datos de memoria del agente;
- Limpieza exhaustiva: borra el directorio de ejecución original y elimina el riesgo de recuperación automática.

Lecturas relacionadas: [[0201] ¡No uses clawdbot openclaw como root! x-cmd publica 0.7.15, un comando para matar todos los agentes en marcha](https://x-cmd.com/blog/260201)
:::

### 🛠️ Instalar OpenClaw

Con x-cmd puedes instalar dependencias y herramientas de Skill con un solo comando y así simplificar el complejo proceso de instalación en un único paso:

```sh
x openclaw --install
```

⚠️ Aunque OpenClaw es extremadamente potente, su adaptación al ecosistema local todavía no es perfecta y requiere permisos sensibles de control del equipo. **Se recomienda encarecidamente no instalarlo en ordenadores personales que contengan datos importantes.**

---

### Usar Ollama para pilotar OpenClaw

Si no tienes Ollama, puedes instalarlo con `x ollama install`.

#### 1. Descargar un modelo local

Para una comprobación rápida, usaremos llama3.2:3b en esta demostración:

```bash
x ollama pull llama3.2:3b
```

Recomendación oficial: para una mejor ejecución lógica, conviene usar modelos con una ventana de contexto amplia (se sugieren 64k tokens o más).

#### 2. Configuración y arranque en un clic

Un único comando completa la configuración y arranca el gateway:

```bash
x ollama launch openclaw
```

![Usando Ollama](/es/image/mod/openclaw.7_1.webp)

En la interfaz interactiva de terminal que se abre, confirma el modelo y pulsa Tab para pasar al siguiente paso:

- Para usuarios de OpenClaw ya inicializados: OpenClaw llamará directamente al modelo local elegido y arrancará el gateway. Después puedes visitar `http://127.0.0.1:18789` en el navegador para comprobar si el despliegue ha ido bien.
- Para usuarios nuevos de OpenClaw: el sistema detectará la configuración ausente y entrará automáticamente en el modo "Asistente de configuración inicial" para guiarte. Puedes seguir los pasos de abajo para completar la configuración.

### Configurar OpenClaw (primer uso)

Si es la primera vez que lo ejecutas, sigue estos pasos para completar los ajustes básicos:

#### 1. Elegir el modo de configuración

Después de leer y aceptar los términos, elegimos "Quickstart":

*   **Quickstart**: te guía automáticamente por la configuración básica, que luego puedes modificar con el comando `configure`.
*   **Manual**: para usuarios avanzados que quieran personalizar los detalles.

#### 2. Selecciona tu modelo de IA

En el paso "Config handling", elige "Use existing values" para usar el modelo de Ollama indicado en el comando `launch`.

#### 3. Omitir la configuración de redes sociales (opcional)

El asistente preguntará si quieres configurar las redes sociales. Para desbloquear el proceso rápido, podemos **omitir este paso** por ahora y priorizar que funcione la interfaz web.

![Configuración de redes sociales](/es/image/mod/openclaw.6_5.webp)

### 4. Configurar skills y hooks

Durante el proceso, el sistema preguntará si quieres configurar las "skills" predefinidas.

*   **Instalación de skills**: puedes confirmar la instalación directamente. El asistente suele preguntar qué gestor de paquetes quieres usar; si tienes Node.js instalado, elige **npm**.
*   **Elegir funciones**: puedes elegir skills según su descripción o simplemente omitirlas (siempre puedes instalarlas más tarde en la conversación).

![Configurar skills](/es/image/mod/openclaw.2_2.webp)

Por último, el asistente preguntará si quieres activar los tres plugins importantes siguientes. Se recomienda activarlos todos:

*   **`boot-md` (arranque)**: carga automáticamente un texto en Markdown cada vez que arranca el bot. Aquí puedes escribir reglas propias, preferencias o el contexto del proyecto.
*   **`command-logger` (registro de comandos)**: anota las operaciones importantes que ejecutas en la terminal. Muy útil para depurar y revisar después.
*   **`session-memory` (memoria de sesión)**: guarda el estado del chat, de modo que el bot "recuerda" el contexto anterior después de reiniciar.

Tras la configuración, elige **Web UI** y visita `http://127.0.0.1:18789` en el navegador para comprobar si el despliegue ha ido bien.

---

Los modelos locales no son todopoderosos. En "inteligencia absoluta" puede que todavía no alcancen a los modelos estrella de la nube, pero en las tres dimensiones de **seguridad, controlabilidad y bajo coste**, los modelos locales ganan.

Cuando un agente de IA empieza a tomar el control de tu ordenador, **la privacidad y el coste importan mucho más que el ranking de modelos.** Ollama + OpenClaw no será la solución más llamativa, pero es la que te deja "tranquilo usándola a largo plazo".
