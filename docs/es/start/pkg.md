---
url: /es/start/pkg.md
---

# El módulo pkg y su ecosistema

El objetivo inicial era sencillo: usar rápido las herramientas pequeñas más habituales en entornos mínimos del sistema y sin permisos privilegiados.

A medida que crecían las necesidades, se amplió la funcionalidad:

::::ul
:::li Gestión de varias versiones
Permite cambiar entre varias versiones de las herramientas, comparable a asdf
:::

:::li Dependencias de tipo plugin
Admite dependencias de tipo plugin basadas en SQLite
:::

:::li Dependencias dinámicas
Admite dependencias dinámicas como alternativa a la compilación estática
:::

:::li Herramientas de ecosistemas de lenguajes
Admite herramientas de pip/npm
:::
::::

Actualmente hay más de 500 herramientas indexadas. El equipo afronta una presión de mantenimiento considerable.

## Principios básicos

::::ol
:::li Seguridad y confianza
- Los binarios de los proyectos oficiales tienen la máxima prioridad
- La autocomplilación como segunda opción
- Mantener la prudencia con fuentes de terceros poco sistemáticas
:::

:::li No duplicar el trabajo existente
- El software a nivel de sistema lo proporcionan los gestores de paquetes del sistema
- Las aplicaciones con configuración compleja usan imágenes de contenedor
- Integrar el módulo asdf para cubrir los paquetes que falten
- El módulo [install](/es/mod/install.md) organiza todos los métodos de instalación
:::

:::li Soltar
- Abandonar proyectos con mantenimiento detenido o con alternativas perfectas
- Reducir la carga cognitiva de los usuarios
- Las entradas agregadas por error se eliminan sin afectar al uso
:::
::::

## Nota de posicionamiento

Considera pkg un **descargador de herramientas habituales y entornos de desarrollo**, no un gestor de paquetes.

| Escenario | Solución recomendada |
|-----------|---------------------|
| Entornos de producción serios | Gestor de paquetes nativo del sistema |
| Aplicaciones con configuración compleja | Enfoque de contenedores |
| Probar una herramienta rápido | `x <software-name>` |
| Gestión de entornos de desarrollo | `x env` |

Se añadirán más herramientas según haga falta. Prioridad: Seguridad > Estabilidad > Disponibilidad
