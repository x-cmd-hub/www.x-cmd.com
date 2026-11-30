---
url: /es/mod/gh/cookbook-1.md
---

# Uso básico

::: tip
¿Para qué reinventar la rueda? ¿Qué ventajas tiene frente a gh?
:::

1. `x gh` se lleva usando internamente desde hace mucho tiempo (desde 2021) e integra muchas funciones.
2. Es más ligero, va integrado en el paquete de instalación de 1MB de x-cmd y solo depende de curl.
3. Queremos un TUI y una interacción más coherentes. Con el mismo diseño completamos la CLI de gitlab, gitee, codeberg, gitea y forgejo.

## El pkg de x-cmd presenta el paquete gh

Ten en cuenta que x-cmd también permite usar cómodamente el comando oficial gh:

::::ul
::: li Activa el paquete oficial `gh`

```bash
x env use gh
```
:::

::: li Prueba `gh` en la sesión actual

```bash
x env try gh  # O actívalo solo en la sesión actual
```
:::
::::
