---
url: /es/mod/sleep/cookbook-1.md
---

# Tareas programadas sin Crontab | x sleep

¿Necesitas ejecutar una tarea de forma recurrente pero te da pereza configurar Crontab? La sintaxis es confusa y es fácil equivocarse.

`x sleep` es una herramienta de tareas recurrentes de x-cmd. **No hace falta Crontab** – un solo comando se encarga de tus tareas recurrentes.

## Inicio rápido

```bash
# Ejecutar el comando cada 5 segundos
x sleep schd -i 5s -- echo "tick"

# Ejecutar el comando cada 5 segundos, detener tras 10 ejecuciones
x sleep schd -i 5s -n 10 -- echo "tick"

# Ejecutar el script de backup cada hora
x sleep schd -i 1h -- backup.sh
```

- Pulsa `Ctrl + C` para detener la tarea recurrente.
- Formato de tiempo: `s` (segundos), `m` (minutos), `h` (horas), `d` (días)

## Casos de uso habituales

### Caso de uso 1: Recordatorio recurrente (cada 25 minutos)

```bash
x sleep schd -i 25m -- say "Haz una pausa"
```

:::tip
Usuarios de macOS: el comando `say` te puede dar recordatorios de voz para hacer una pausa!
:::

### Caso de uso 2: Probar un bucle (cada 10 segundos)

```bash
x sleep schd -i 10s -n 5 -- make test
```

`-n 5` significa que se detiene automáticamente después de 5 ejecuciones.

### Caso de uso 3: Vigilar los logs (cada segundo)

```bash
x sleep schd -i 1s -- tail -n 10 /var/log/system.log
```

## Comparación con Crontab

| Requisito | Crontab | x sleep schd |
|-------------|---------|--------------|
| Cada 5 segundos | ❌ No compatible | `x sleep schd -i 5s cmd` |
| Cada minuto | `* * * * * cmd` | `x sleep schd -i 1m cmd` |
| Cada hora | `0 * * * * cmd` | `x sleep schd -i 1h cmd` |
| A diario a medianoche | `0 0 * * * cmd` | `x sleep schd -i 1d cmd` |

## FAQ

### Q: ¿En qué se diferencia de Crontab?

Las diferencias principales:
- **Más simple**: no necesitas recordar una sintaxis de tiempo compleja
- **A nivel de segundos**: la unidad mínima de Crontab son los minutos, schd admite segundos
- **Temporal**: no hace falta editar archivos de configuración, ideal para tareas temporales
- **Interrumpible**: pulsa Ctrl+C para detenerlo en cualquier momento, con Crontab hay que eliminarlo a mano

### Q: ¿La tarea se detiene si cierro la ventana?

Sí, se detiene. `x sleep schd` se ejecuta como proceso en primer plano y termina al cerrar la ventana. Para ejecutarlo en segundo plano, combínalo con `nohup`:

```bash
nohup x-cmd sleep schd -i 1h -- backup.sh &
```
