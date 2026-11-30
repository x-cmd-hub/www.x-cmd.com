---
url: /es/mod/winget/cookbook-1.md
---

# x winget - Gestor de paquetes de Windows eficiente

## Introducción

El módulo `x winget` ofrece una solución de gestión de paquetes eficiente para desarrolladores y administradores de sistemas en Windows. Funciona en terminales como WSL2 o Git Bash, así que puedes usar la herramienta de línea de comandos `winget` para instalar, actualizar y desinstalar programas de Windows sin abrir PowerShell. `x winget` simplifica el flujo de gestión de paquetes de Windows, mejora la eficiencia y te deja centrarte más en las tareas de desarrollo.

## Funciones principales

`x winget` ofrece las siguientes funciones principales:

::::ul
:::li Integración fluida
Usa los comandos de winget directamente en terminales WSL2 o Git Bash, sin tener que cambiar de terminal
:::

:::li Integración con los comandos de winget
Invoca directamente los comandos de winget para instalar, actualizar y desinstalar software de forma rápida
:::

:::li Configuración de los mirrors de origen
Configuración de mirrors de origen integrada para usuarios de China continental, con cambio a un clic a mirrors domésticos (como USTC) para acelerar las descargas
:::

:::li Autocompletado potente
Ofrece un autocompletado potente de comandos y parámetros que hace la experiencia mucho más cómoda
:::

:::li Configuración del proxy
Permite configurar servidores proxy para usarlos en entornos de red restringidos
:::

:::li Función de búsqueda
Integra la búsqueda de DuckDuckGo para encontrar información sobre software. Ofrece dos modos de búsqueda:
- `x winget : <keyword>`: busca palabras clave en learn.microsoft.com y github.com/microsoft/winget-pkgs
- `x winget :: <keyword>`: usa DuckDuckGo y el módulo de IA para resumir y filtrar los resultados de búsqueda
:::
::::

## Inicio rápido

### Instalar software

Usa el comando `install` o `add` para instalar software:

```bash
x winget install 7zip
```

Esto instala 7-Zip con `winget`. Puedes añadir el parámetro `-i` o `--installed` para listar el software instalado, y el parámetro `-a` o `--all` para listar todo el software disponible.

### Gestionar los mirrors de origen

Usa el comando `mirror` para gestionar los mirrors de origen de `winget`:

- Establecer el mirror USTC:

```bash
x winget mirror set ustc
```

- Listar todos los mirrors de origen disponibles:

```bash
x winget mirror ls
```

- Mostrar el mirror de origen actual:

```bash
x winget mirror current
```

- Quitar el mirror de origen:

```bash
x winget mirror unset ustc  # Quitar el mirror USTC
x winget mirror unset all   # Forzar el reset de todos los mirrors de origen
```

### Configurar el proxy

Usa el comando `proxy` para configurar el proxy de `winget`:

- Establecer el proxy:

```bash
x winget proxy use http://127.0.0.1:8080
```

- Establecer un proxy temporal (solo válido en la shell actual):

```bash
x winget proxy try http://127.0.0.1:8080
```

### Listar el software instalado

Usa el comando `ls` o `list` para listar el software instalado:

```bash
x winget ls
x winget ls -i # Igual que x winget ls --installed
```

Usa el comando `la` para listar todo el software disponible:

```bash
x winget la
```

### Usar la búsqueda de DuckDuckGo

Usa los comandos `:` o `::` para buscar en DuckDuckGo:

- Búsqueda simple:

```bash
x winget : 7zip
```

- Búsqueda asistida por IA:

```bash
x winget :: "winget source"
```

### Ejecutar comandos nativos de winget

Usa `--` para ejecutar comandos nativos de `winget`:

```bash
x winget -- search notepad++
```

## Resumen

El módulo `x winget` ofrece una interfaz sencilla pero potente para gestionar paquetes de Windows. Con sus funciones, puedes administrar el software de tu sistema Windows de forma más eficiente. Para más información, visita [https://x-cmd.com](https://x-cmd.com).
