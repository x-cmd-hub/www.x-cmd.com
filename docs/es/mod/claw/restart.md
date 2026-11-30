---
url: /es/mod/claw/restart.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> restart

Reiniciar el servicio en segundo plano de x claw y reconectar las plataformas IM


::: tip Reinicie el demonio x-claw-service y restaure todas las conexiones IM activas.
Si no hay ningún chat de IM activo, no se conectará ninguna plataforma automáticamente.

Use `x claw connect <im>` / `x claw disconnect <im>` para gestionar las conexiones.
:::


## Ejemplos

Escenario: reiniciar el servicio y restaurar las conexiones IM activas

```sh
x claw restart
```

Escenario: reiniciar la puerta de enlace tras cambios de configuración

```sh
x claw restart
```

## Uso

```sh
x claw restart
```