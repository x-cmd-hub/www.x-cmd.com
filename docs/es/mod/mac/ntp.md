---
url: /es/mod/mac/ntp.md
---
# x mac ntp

Gestionar la configuración del Protocolo de tiempo de red (NTP)

## Ejemplos

Mostrar el estado actual de NTP

```sh
x mac ntp status
```

Activar la sincronización de la hora de red para que el sistema sincronice la hora automáticamente

```sh
x mac ntp enable
```

Establecer el servidor NTP en time.asia.apple.com

```sh
x mac ntp set time.asia.apple.com
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac ntp status](#x-mac-ntp-status) | Mostrar el estado actual de NTP, incluidos si está activado y el servidor de tiempo configurado |
| [x mac ntp enable](#x-mac-ntp-enable) | Activar la sincronización de la hora de red para que el sistema sincronice la hora automáticamente |
| [x mac ntp disable](#x-mac-ntp-disable) | Desactivar la sincronización de la hora de red y detener las actualizaciones automáticas de la hora |
| [x mac ntp set](#x-mac-ntp-set) | Establecer la dirección del servidor NTP |


### x mac ntp status

Mostrar el estado actual de NTP, incluidos si está activado y el servidor de tiempo configurado


- **Uso**:

```sh
x mac ntp status
```

### x mac ntp enable

Activar la sincronización de la hora de red para que el sistema sincronice la hora automáticamente


- **Uso**:

```sh
x mac ntp enable
```

### x mac ntp disable

Desactivar la sincronización de la hora de red y detener las actualizaciones automáticas de la hora


- **Uso**:

```sh
x mac ntp disable
```

### x mac ntp set

Establecer la dirección del servidor NTP


- **Uso**:

```sh
x mac ntp set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | dirección del servidor NTP |
