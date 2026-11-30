---
url: /es/mod/hotkey.md
---
# x hotkey

Enlazar atajos de teclado con widgets útiles en Bash/Zsh



  co (Ctrl+X):          Enviar los errores "command not found" a la IA para obtener ayuda

  fzf-history (Ctrl+R): Buscar de forma difusa en el historial con FZF

  fzf-file (Ctrl+T):    Búsqueda interactiva de archivos con FZF

  fzf-cd (Alt+C):       Salto rápido entre directorios con FZF


::: tip
Solo admite entornos Bash y Zsh
:::


## Ejemplos

Prueba el widget co temporalmente. Pulsa Ctrl+X para obtener ayuda de la IA

```sh
x hotkey try co
```

Activa los atajos de forma permanente. Ctrl+R historial, Ctrl+T archivos, Alt+C directorios

```sh
x hotkey use fzf-history fzf-file fzf-cd
```

Quita fzf-cd del inicio. Todavía se puede usar ahora, Alt+C queda inefectivo tras reabrir el shell

```sh
x hotkey unuse fzf-cd
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hotkey try](/es/mod/hotkey/try.md) | Prueba los atajos temporalmente. Se pierden al reabrir el shell |
| [x hotkey use](/es/mod/hotkey/use.md) | Activar los atajos de forma permanente |
| [x hotkey unuse](/es/mod/hotkey/unuse.md) | Quita los atajos del inicio (la sesión actual sigue funcionando, inefectivos tras reabrir el shell) |
| [x hotkey co](/es/mod/hotkey/co.md) | Configuración del widget de asistente de IA |
