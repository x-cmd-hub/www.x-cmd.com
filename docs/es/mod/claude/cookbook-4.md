---
url: /es/mod/claude/cookbook-4.md
---

# Tutorial para conectar Claude Code con el modelo Kimi Code - Asistente de programación con IA que entiende mejor el chino

## 🤔 ¿Por qué elegir `x claude kimi`?

1.  **⚡ Configuración simplificada**: Adiós a la configuración tediosa, ya no necesitas consultar la documentación de Claude Code para averiguar cómo modificar las variables de entorno o la Base URL.
2.  **🤝 Lo mejor de ambos mundos**: Conservas la excelente orquestación de tareas y la ejecución en terminal de Claude Code, y a la vez disfrutas del profundo conocimiento de Kimi sobre los comentarios en chino y los estándares de código localizados.
3.  **⚡ Configuración rápida**: Todo el proceso de adaptación tarda menos de 5 segundos.

## 🚀 Inicio rápido

No necesitas configurar proxies complejos ni editar archivos `config` a mano, solo sigue estos pasos:

### 1️⃣ Configura la API Key de Kimi Code

Tras obtener la [API Key de Kimi Code](https://www.kimi.com/code/console), no necesitas modificar a mano archivos de configuración complejos. Usa el comando interactivo de `x-cmd` para inicializar el entorno.

```bash
# Configurar la API key de Kimi Code
x kimi init
```

- **Configuración interactiva**: El sistema te pedirá que introduzcas la API Key que acabas de obtener y que elijas el modelo de IA que se va a usar (por ejemplo, kimi-for-code).

- **Guardado automático**: x-cmd configurará la clave de forma segura en las variables de entorno globales, para que la usen las llamadas posteriores de `x claude` y de los módulos relacionados con kimi.

### 2️⃣ Un comando abre un mundo nuevo

Escribe directamente en la terminal:

```bash
x claude kimi
```

Una vez completada la configuración, se encarga automáticamente de todo el trabajo de adaptación (incluidas la instalación de dependencias y la configuración del entorno) y abre directamente la interfaz de siempre de Claude Code.

### 3️⃣ ¡Empieza a programar!

Ahora puedes darle órdenes como de costumbre:
*   "Ayúdame a analizar el cuello de botella de rendimiento de este componente de React."
*   "A partir de la documentación más reciente de la interfaz en chino, escríbeme un módulo de llamadas a la API."
*   "Añade comentarios detallados en chino a esta lógica."

Te darás cuenta de que no solo responde rápido, sino que además entiende con mucha precisión los requisitos expresados en chino.

## ❓ Preguntas frecuentes (FAQ)

### ❌ P1: ¿Usar x claude kimi afecta a las funciones originales de Claude Code?

No. La esencia de `x claude kimi` es sustituir el motor de inferencia subyacente (Model Backend). Las potentes capacidades de agente de Claude Code (leer archivos, ejecutar comandos de prueba, buscar código) se conservan; ahora simplemente sigue la planificación de instrucciones de Kimi.

### 🔑 P2: ¿Tengo que introducir la API Key cada vez que la use?

No. `x-cmd` gestiona tu configuración de forma segura. Después de la primera configuración, solo tienes que introducir `x claude kimi` para entrar directamente en modo de trabajo.

### 💪 P3: ¿El modelo de Kimi es realmente lo bastante potente para trabajar con código?

`x claude kimi` conecta con el modelo **kimi-for-code**, optimizado específicamente para el código. En las pruebas reales muestra una gran capacidad de razonamiento lógico con contextos largos, especialmente al trabajar con bases de código heredadas de gran tamaño. Combinado con la función de búsqueda de Claude Code, los resultados suelen superar las expectativas.
