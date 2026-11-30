---
url: /es/mod/claude/cookbook-10.md
---

# Guía para conectar Claude Code con la GPU doméstica de Moore Threads - Configuración de x claude mthreads

## 🤔 ¿Por qué elegir `x claude mthreads`?

1.  **🇨🇳 Doméstica, propia y controlable**: la GPU doméstica MTT S5000 ofrece capacidad de cómputo a plena precisión y una optimización profunda de la colaboración entre software y hardware; se acabaron las preocupaciones por los "cuellos de botella" de cómputo.
2.  **⚡ Alta relación calidad-precio**: 30 días de prueba gratuita por tiempo limitado, con un límite de 100 desarrolladores al día; después, las tarifas de los paquetes cuestan solo 1/3 de Claude Pro, con más de 3 veces el uso.
3.  **🧠 Modelo de programación**: el modelo GLM-4.7 se sitúa en el primer escalón de la tabla de Code Arena, optimizado específicamente para escenarios de código.
4.  **🔧 Acceso sin barreras**: olvídate de la configuración engorrosa, no hace falta estudiar las variables de entorno ni la Base URL, la adaptación se completa en 10 segundos.

## 🚀 Inicio rápido

No necesitas configurar proxies complejos ni editar a mano archivos `config`, solo sigue estos pasos:

### 1️⃣ Configurar la API Key de Moore Threads

Una vez que tengas la [API Key de Moore Threads](https://code.mthreads.com/), no necesitas modificar a mano archivos de configuración complejos. Basta con usar el comando interactivo de `x-cmd` para inicializar el entorno.

```bash
# Configurar la API key de mthreads
x mthreads init
```

- **Configuración interactiva**: el sistema te pedirá que introduzcas la API Key que acabas de obtener y que elijas el modelo de IA a usar (como glm-4.7).

- **Guardado automático**: x-cmd guarda la clave de forma segura en las variables de entorno globales para que la usen más tarde `x claude` y los módulos relacionados con mthreads.

### 2️⃣ Un comando abre un mundo nuevo

Escribe directamente en la terminal:

```bash
x claude mt
```

Una vez terminada la configuración, se ocupará automáticamente de todo el trabajo de adaptación (incluida la instalación de dependencias y la configuración del entorno) y abrirá directamente la interfaz de Claude Code de toda la vida.

### 3️⃣ ¡A programar!

Ahora ya puedes darle órdenes como de costumbre:
*   "Ayúdame a refactorizar este proyecto de Python y optimizar los cuellos de botella de rendimiento."
*   "Con la documentación técnica china más reciente, ayúdame a escribir un módulo."
*   "Analiza los posibles problemas de este código y explícalos en chino."

Notarás que no solo responde rápido, sino que la comprensión de GLM-4.7 en escenarios de programación en chino es muy precisa.

## ❓ Preguntas frecuentes (FAQ)

### ❌ P1: ¿Afecta el uso de x claude mt al funcionamiento original de Claude Code?

No. La esencia de `x claude mt` es sustituir el motor de inferencia subyacente (Model Backend). Las potentes capacidades de agente de Claude Code (leer archivos, ejecutar comandos de prueba, buscar en el código) se conservan; ahora simplemente sigue la planificación de instrucciones del modelo GLM-4.7.

### 🔑 P2: ¿Tengo que introducir la API Key cada vez que la uso?

No. `x-cmd` se encarga de gestionar tu configuración de forma segura. Después de la primera configuración, basta con escribir `x claude mt` para entrar directamente en el estado de trabajo.

### 💪 P3: ¿La capacidad de programación de GLM-4.7 es realmente lo bastante fuerte?

GLM-4.7 es un modelo de programación muy eficiente, optimizado en profundidad por Moore Threads en colaboración con Silicon Flow, y se sitúa en el primer escalón de la tabla de Code Arena. En las pruebas reales demuestra una fuerte capacidad de razonamiento lógico con contextos largos. Junto con la capacidad de cómputo a plena precisión de la MTT S5000, tanto la velocidad de respuesta como la calidad del código están garantizadas.

### 🌐 P4: ¿Qué diferencia hay con otros adaptadores de modelos domésticos (como x claude kimi)?

Ambos ofrecen una excelente experiencia con modelos domésticos, pero con un enfoque ligeramente distinto:
- **x claude kimi**: el modelo Kimi Code tiene más ventajas en contextos ultralargos (2 millones de palabras) y en la comprensión de documentos chinos, adecuado para trabajar con bases de código heredadas de gran tamaño.
- **x claude mt**: basado en la capacidad de cómputo de la GPU doméstica MTT S5000, GLM-4.7 rinde de forma excelente en velocidad de generación de código y ofrece precios más competitivos, adecuado para quien prioriza la relación calidad-precio y las alternativas domésticas.
