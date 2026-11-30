---
url: /es/mod/ohmyposh/cookbook-1.md
---

# x ohmyposh - Embellece tu terminal

## Vista previa interactiva de los temas del terminal

`x ohmyposh` es un módulo mejorado para [oh-my-posh](https://ohmyposh.dev). Solo ejecuta el siguiente comando para abrir una app interactiva donde previsualizar varios temas del terminal.

```sh
x ohmyposh
```

![x ohmyposh](/es/image/mod/ohmyposh.1_1.webp)

::: tip
En la app interactiva, la parte izquierda muestra los nombres de los temas y la derecha los estilos de efecto de cada tema. Cuando selecciones uno y pulses Enter, podrás usar el tema indicado
:::

## Ver el tema en uso

El siguiente comando muestra el tema del terminal que se está usando:
```sh
x ohmyposh current
```

![x ohmyposh current](/es/image/mod/ohmyposh.1_2.webp)

## Establecer un tema

El módulo `x ohmyposh` incluye `120+` temas de terminal integrados. Usa el comando `x ohmyposh ls` para ver todos los temas disponibles.

Si quieres cambiar el tema del terminal, usa el comando `x ohmyposh use` para aplicar un tema nuevo en el entorno global:

```sh
x ohmyposh use montys
x ohmyposh use half-life
```

## Usa temas distintos en entornos distintos

`x ohmyposh` permite indicar temas de terminal distintos para entornos distintos, lo que te ayuda a saber de un vistazo en qué entorno estás.

```sh
# Usar el tema half-life en el terminal de VSCode
x ohmyposh use --vscode half-life

# Usar el tema blueish en Windows Terminal
x ohmyposh use --windows blueish
```

También puedes asignar temas distintos a distintos entornos de shell.
```sh
# Usar el tema 'montys' en el entorno PowerShell
x ohmyposh use --shell powershell montys

# Usar el tema 'half-life' en el entorno Fish Shell
x ohmyposh use --shell fish half-life
```

## Personalizar el tema del terminal

El módulo `x ohmyposh` admite temas de terminal personalizados. Puedes crear tus propios temas y aplicarlos con el comando `x ohmyposh use`.

```sh
x ohmyposh use /path/to/my-theme.json
```

::: info
x ohmyposh admite archivos de tema personalizados en formato JSON
:::

---
[Más] Para saber más sobre el módulo ohmyposh, visita el sitio web oficial de x-cmd - x-cmd.com/mod/ohmyposh
