---
url: /es/mod/git/cookbook-1.md
---

# x git - Herramienta para mejorar los comandos de Git

Como desarrollador, ¿trabajas con Git todos los días? `x git` añade una serie de funciones prácticas sobre el Git nativo y hace que tu flujo de trabajo con Git sea más eficiente.

## Inicio rápido

```sh
x git status          # Ver el estado
x git br              # Ver las ramas
x git lg              # Ver el historial de commits
```

## Mejoras en las operaciones habituales

Adiós a las operaciones de Git tediosas:

::::ul
:::li `x git undo`
Deshace la última operación, sea staging o commit, y vuelve atrás fácilmente
:::

:::li `x git recent`
Muestra las ramas visitadas recientemente para cambiar de una a otra rápido
:::

:::li `x git clean`
Limpia los archivos sin seguimiento con selección interactiva
:::
::::

## Operaciones interactivas

Selección interactiva con fzf:

```sh
x git add -p          # Staging interactivo
x git br fz           # Selección interactiva de rama
x git checkout fz     # Checkout interactivo
```

## Plantillas de commit

Estandariza los mensajes de commit empezando por plantillas:

```sh
x git commit          # Commit usando una plantilla
x git cm "fix: bug"   # Commit rápido
```

## Logs mejorados

Consulta el historial de commits de forma más intuitiva:

```sh
x git lg
```

## Referencia de alias

| Comando | Descripción |
|---------|-------------|
| `x git st` | status |
| `x git br` | branch |
| `x git co` | checkout |
| `x git lg` | Log mejorado |

::: tip
`x git` es totalmente compatible con los comandos nativos de Git. Puedes elegir libremente entre usar las funciones mejoradas o los comandos nativos.
:::
