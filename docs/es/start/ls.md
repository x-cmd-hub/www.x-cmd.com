---
url: /es/start/ls.md
---

# ls -- Navegación de archivos

Explorar y gestionar archivos es una tarea frecuente. Además de yazi, eza, lf y ranger, x-cmd también ha desarrollado `ls` y `stat`, que solo dependen de shell/awk, además de `ll` basado en fzf.

Cada herramienta se adapta a un escenario distinto: elige según tus necesidades reales.

## Módulos de x-cmd

::::ul
:::li módulo ls
- Solo depende de shell/awk, sin dependencias de terceros
- Disponible con el paquete principal de x-cmd de 1MB
- Bueno para explorar directorios profundos como los árboles de fuentes de proyectos Java
:::

:::li módulo stat
- Solo depende de shell/awk
- Muestra el estado detallado de los archivos
:::

:::li módulo ll
- Depende de fzf (se descarga automáticamente)
- Bueno para buscar y localizar archivos en carpetas grandes
- Navegación rápida con las flechas
- Vista previa de los datos con herramientas de propósito general (jq, yq, bat, etc.)
:::
::::

## Herramientas de pkg

### eza

eza es el sucesor de exa, está escrito en Rust y admite varios modos de exploración.

```bash
x eza
```

```bash
x env use eza
eza
```

### yazi

```bash
x yazi
```

Un gestor de archivos de terminal escrito en Rust.

### lf

```bash
x lf
```

O

```bash
x env use lf
lf
```

### ranger

Un gestor de archivos escrito en Python.

## Búsqueda plana de archivos

- **find**: Comando de búsqueda tradicional
- **fd**: Alternativa a find más fácil de usar
- **rg**: Busca en el contenido de los archivos de forma recursiva

## Generar árboles de directorios

### comando tree

```bash
x cosmo tree
```

### eza --tree

```bash
x eza --tree
x eza -T
```

## Resumen

Cada herramienta se adapta a un escenario distinto:

| Escenario | Herramienta recomendada |
|-----------|------------------------|
| Navegación ligera | ls, stat |
| Búsqueda en grandes conjuntos de archivos | ll |
| Listado moderno | eza |
| Gestor de archivos completo | yazi, lf, ranger |
| Árboles de directorios | tree, eza -T |
| Localización de archivos | fd, rg |

x-cmd baja la barrera de instalación, así puedes elegir con más libertad la herramienta adecuada para cada escenario.
