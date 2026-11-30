---
url: /es/mod/notify.md
---
# x notify

Enviar notificaciones de escritorio multiplataforma usando el backend nativo del sistema operativo (macOS, Linux, Windows / WSL)


::: tip
Dependencias del backend: osascript en macOS, notify-send (libnotify) en Linux, PowerShell en Windows / WSL.
:::

::: tip
Las comillas y las barras invertidas en msg y title se escapan automáticamente por plataforma.
:::

::: tip
`display notification` de macOS no admite iconos personalizados; --icon se ignora en macOS.
:::


## Ejemplos

Ejemplo: Enviar una notificación con el título predeterminado

```sh
x notify "build finished"
```

Ejemplo: Usar un título de notificación personalizado

```sh
x notify --title "Build" "build finished"
```

Ejemplo: Usar un icono personalizado en Linux/Windows

```sh
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## Uso

```sh
x notify <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Mensaje de notificación |
