---
url: /es/mod/pkg/cookbook-1.md
---

# x pkg - Descarga y gestión de herramientas de línea de comandos

¿Preocupado por instalar herramientas de línea de comandos? ¿No quieres usar gestores de paquetes complejos? ¡`x pkg` está pensado para ti! Más de 500 herramientas seleccionadas, sin necesidad de privilegios de root, instalación con un clic y listos para usar.

## Inicio rápido

Instala herramientas con una sola línea:

```sh
x pkg install jq       # Instala jq
x pkg install fzf     # Instala fzf
x pkg install bat     # Instala bat
```

## Tres formas de uso

`x pkg` ofrece opciones de uso flexibles:

::::ul
:::li Ejecución directa
Sin instalación, invocación directa y sin contaminar el entorno
```sh
x jq '.foo' data.json
```
:::

:::li Uso en la sesión
Disponible en la sesión de shell actual
```sh
x pkg try jq
jq '.foo' data.json
```
:::

:::li Instalación global
Se añade permanentemente al PATH, disponible en todas las shells
```sh
x pkg use jq
jq '.foo' data.json
```
:::
::::

## Búsqueda de herramientas

¿No estás seguro de si la herramienta que necesitas está disponible? Búscala primero:

```sh
x pkg search json      # Busca herramientas relacionadas con JSON
x pkg search git       # Busca herramientas relacionadas con Git
x pkg ls               # Lista todas las herramientas disponibles
```

## Gestión de herramientas

Gestionar las herramientas instaladas es igual de sencillo:

```sh
x pkg ls installed     # Muestra las herramientas instaladas
x pkg rm <tool>        # Desinstala una herramienta
x pkg upgrade          # Actualiza las herramientas
```

## Categorías de herramientas

`x pkg` reúne una selección de herramientas de uso habitual:

*   **Herramientas de desarrollo**: git, docker, kubectl
*   **Procesamiento de texto**: jq, yq, fzf, bat
*   **Herramientas de sistema**: htop, btop, curl, wget
*   **Herramientas de red**: httpie, curlie

::: tip
Todas las herramientas están probadas y optimizadas para funcionar de forma estable en distintas plataformas. ¡No hace falta que te preocupes por los problemas de dependencias!
:::
