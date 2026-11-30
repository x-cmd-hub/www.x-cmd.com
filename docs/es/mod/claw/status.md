---
url: /es/mod/claw/status.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> status

Mostrar el estado del servicio de puerta de enlace


::: tip De forma predeterminada se genera un formato de bloques legible por personas con Overview / Heartbeat / IM Connections / Cron Jobs.
Usa `x claw status --yaml` para obtener una salida legible por máquina.
:::


## Ejemplos

Escenario: Comprobar rápidamente si la puerta de enlace está activa y revisar las conexiones de mensajería y el estado del Agente

```sh
x claw status
```

Escenario: Generar YAML para que lo analice un script

```sh
x claw status --yaml
```

## Uso

```sh
x claw status [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yaml` | Generar YAML legible por máquina (igual que el comportamiento anterior de x claw status) |
