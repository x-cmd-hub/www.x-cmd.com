---
url: /es/mod/claude/cookbook-2.md
---

# Tutorial para conectar Claude Code con el modelo Zhipu GLM-5 - Guía de configuración de x claude zhipu

## 🤔 ¿Por qué elegir `x claude zhipu`?

1.  **⚡ Configuración simplificada**: Adiós a la configuración tediosa, ya no necesitas consultar la documentación de Claude Code para averiguar cómo modificar las variables de entorno o la Base URL.
2.  **🤝 Lo mejor de ambos mundos**: Conservas la excelente orquestación de tareas y la ejecución en terminal de Claude Code, y a la vez disfrutas del nivel profesional de Zhipu AI en generación de código y corrección de errores.
3.  **⚡ Configuración rápida**: Todo el proceso de adaptación tarda menos de 5 segundos.

## 🚀 Inicio rápido

No necesitas configurar proxies complejos ni editar archivos `config` a mano, solo sigue estos pasos:

### 1️⃣ Configura la API Key de Zhipu AI

Tras obtener la [API Key de Zhipu AI](https://open.bigmodel.cn/usercenter/proj-mgmt/apikeys), no necesitas modificar a mano archivos de configuración complejos. Usa el comando interactivo de `x-cmd` para inicializar el entorno.

```bash
# Configurar la API key de Zhipu
x zhipu init
```

- **Configuración interactiva**: El sistema te pedirá que introduzcas la API Key que acabas de obtener y que elijas el modelo de IA que se va a usar (por ejemplo, glm-5).

- **Guardado automático**: x-cmd configurará la clave de forma segura en las variables de entorno globales, para que la usen las llamadas posteriores de `x claude` y de los módulos relacionados con zhipu.

### 2️⃣ Un comando abre un mundo nuevo

Escribe directamente en la terminal:

```bash
x claude zhipu
```

Una vez completada la configuración, se encarga automáticamente de todo el trabajo de adaptación (incluidas la instalación de dependencias y la configuración del entorno) y abre directamente la interfaz de siempre de Claude Code.

### 3️⃣ ¡Empieza a programar!

Ahora puedes darle órdenes como de costumbre:
*   "Ayúdame a refactorizar esta función de Python para mejorar la legibilidad del código."
*   "Analiza la complejidad temporal de este código JavaScript."
*   "Genera la estructura de las tablas de base de datos que corresponden a este documento de requisitos."

Te darás cuenta de que no solo comprende bien, sino que además razona con claridad cuando se topa con lógica compleja, y con un alto nivel de calidad de código.

## ❓ Preguntas frecuentes (FAQ)

### ❌ P1: ¿Usar x claude zhipu afecta a las funciones originales de Claude Code?

No. La esencia de `x claude zhipu` es sustituir el motor de inferencia subyacente (Model Backend). Las potentes capacidades de agente de Claude Code (leer archivos, ejecutar comandos de prueba, buscar código) se conservan; ahora simplemente sigue la planificación de instrucciones de Zhipu AI.

### 🔑 P2: ¿Tengo que introducir la API Key cada vez que la use?

No. `x-cmd` gestiona tu configuración de forma segura. Después de la primera configuración, solo tienes que introducir `x claude zhipu` para entrar directamente en modo de trabajo.

### 💪 P3: ¿El modelo de Zhipu AI es lo bastante potente para trabajar con código?

`x claude zhipu` conecta con el **último modelo GLM-5 publicado por Zhipu AI**, que se ha optimizado de forma integral para la comprensión, la generación y la depuración de código.
