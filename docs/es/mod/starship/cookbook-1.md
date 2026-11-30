---
url: /es/mod/starship/cookbook-1.md
---

# x starship - Embellece tu terminal

## Vista previa interactiva de los temas de terminal

`x starship` es un módulo mejorado para [starship](https://starship.rs). Solo tienes que ejecutar el siguiente comando para abrir una APP interactiva y previsualizar varios temas de terminal.

```sh
x starship
```

![x starship](/es/image/mod/starship.1_1.webp)

::: tip
En la APP interactiva, la izquierda muestra los nombres de los temas y la derecha el aspecto de cada estilo. Tras seleccionar con Enter, puedes usar el tema de terminal elegido
:::

## Ver el tema que estás usando

El siguiente comando muestra el tema de terminal que se está usando actualmente:

```sh
x starship current
```

![x starship current](/es/image/mod/starship.1_2.webp)

## Fijar un tema

El módulo `x starship` incluye varios temas de terminal integrados. Con el comando `x starship ls` puedes ver todos los temas disponibles.

Si quieres cambiar el tema de terminal, usa el comando `x starship use` para aplicar un tema nuevo en el entorno global:

```sh
x starship use gruvbox-rainbow
x starship use pastel-powerline
```

## Usar temas distintos en distintos entornos

`x starship` permite indicar un tema diferente para cada entorno de terminal, lo que hace más fácil distinguir los entornos entre sí.

```sh
# Fijar el tema jetpack para el entorno de terminal de VSCode
x starship use --vscode jetpack

# Fijar el tema pastel-powerline para el entorno de Windows Terminal
x starship use --windows pastel-powerline
```

También puedes fijar temas distintos para distintos entornos de Shell.

```sh
# Fijar el tema 'pastel-powerline' para el entorno de PowerShell
x starship use --shell powershell pastel-powerline

# Fijar el tema 'jetpack' para el entorno de Fish Shell
x starship use --shell fish jetpack
```

## Personalizar el tema de terminal

El módulo `x starship` admite temas de terminal personalizados por el usuario. Puedes crear tus propios temas de terminal y aplicarlos con el comando `x starship use`.

```sh
x starship use /path/to/my-theme.json
```

::: info
x starship admite archivos de tema propios en formato JSON
:::

---
[Más] Para más información sobre el módulo starship, visita el sitio web oficial de x-cmd - x-cmd.com/mod/starship
