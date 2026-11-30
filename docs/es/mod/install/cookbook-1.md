---
url: /es/mod/install/cookbook-1.md
---

# x install - Tu cuchillo suisse para instalar software en cualquier plataforma

En el mundo de la línea de comandos, instalar software es una tarea habitual. Pero ¿alguna vez te has frustrado buscando y ejecutando los comandos de instalación correctos en distintos sistemas operativos (distribuciones de Linux, macOS, Windows/WSL)? `apt`, `yum`, `dnf`, `pacman`, `brew`, `scoop`, `winget`... Gestores de paquetes distintos, formatos de comando distintos y, a veces, la necesidad de configurar PPAs o las fuentes de los repositorios: todo eso puede interrumpir tu flujo de trabajo.

Ahora, con `x install`, ¡te despides de esos problemas! Como un cuchillo suisse, busca ser tu punto de entrada único para instalar software, ayudándote a encontrar y ejecutar rápido los comandos de instalación que encajan con tu sistema actual.

<Terminal demo="/cookbook/mod/install.en.json" size="large" />

## Exploración interactiva: tu mercado de software personal

Cuando solo tienes una idea vaga del software que quieres instalar, o quieres ver qué tesoros guarda la colección de `x install`, ejecutar el comando `x install` directamente abre una interfaz interactiva potente (normalmente basada en `fzf` u otras herramientas similares).

```sh
x install
```

![x install](/es/image/mod/install.1_1.en.webp)

En esta interfaz puedes:

::::ol
:::li Búsqueda difusa
Escribe palabras clave y la lista se filtrará en tiempo real, localizando rápido el software que buscas
:::

:::li Vista previa en tiempo real
Selecciona un software y la ventana de vista previa de la derecha mostrará de inmediato la información detallada sobre él, que incluye:
- Nombre del software (Name)
- Sitio web oficial (Homepage)
- Descripción (Description)
- Lenguaje principal (Language)
- **Comando de instalación principal (cmd)**: `x install` muestra de forma inteligente el método de instalación más adecuado y su origen según tu sistema operativo y entorno actuales
:::

:::li Seleccionar y ejecutar
Cuando encuentres el software que quieres, pulsa Enter y `x install` te guiará para confirmar y ejecutar el comando de instalación elegido
:::
::::

Esta experiencia interactiva es como llevar contigo un mercado de software portátil y bajo demanda.

## Golpe de precisión: obtén directamente las instrucciones de instalación

Si ya sabes exactamente qué software quieres instalar, como `docker` o `dust`, puedes pasar el nombre del software directamente como argumento a `x install`.

```sh
x install docker
x install dust
```

`x install` buscará rápido la información de `docker`, analizará tu entorno actual (por ejemplo, si es Ubuntu o macOS) y luego listará con claridad los comandos de instalación recomendados. Si existen varios métodos de instalación (gestores de paquetes del sistema, scripts oficiales, Snap, etc.), puede ofrecerte opciones para que elijas. Tras la confirmación, la instalación puede empezar.

Sean herramientas de desarrollo comunes o programas utilitarios de nicho, siempre que estén en la base de datos de `x install`, puedes obtener rápido las instrucciones de instalación y ejecutarla por esta vía.

## Mantente al día: actualiza tu base de datos de instalaciones

El mundo del software cambia a toda velocidad, con versiones y métodos de instalación que aparecen constantemente. Para que la información que ofrece `x install` siga siendo precisa y útil, necesitas actualizar sus metadatos con regularidad.

```sh
x install --update
```

::: tip
Al ejecutar este comando, x-cmd descarga la base de datos más reciente de información de instalación de software desde su fuente configurada, para que siempre encuentres los métodos de instalación más actuales y mejores
:::

---

`x install` simplifica en gran medida la complejidad de la instalación de software entre plataformas gracias a su interacción concisa y a la lógica inteligente del backend. Tanto si eres nuevo en la línea de comandos como si llevas años en ella, te ahorrará mucho tiempo buscando documentación y comandos, para que puedas centrarte en lo que de verdad importa. Prueba `x install` ahora y disfruta de un flujo de trabajo en la terminal más fluido.
