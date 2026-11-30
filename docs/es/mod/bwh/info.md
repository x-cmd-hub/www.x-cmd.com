---
url: /es/mod/bwh/info.md
---
# x bwh info

Ver información detallada sobre su VPS.

## Ejemplos

Obtener información del VPS e imprimir en la terminal

```sh
x bwh info get
```

Ver información del VPS en ejecución

```sh
x bwh info live
```

Obtener información del sistema VPS en uso actualmente y opcionalmente instalado

```sh
x bwh info availableos
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x bwh info get](#x-bwh-info-get) | Obtener información del VPS |
| [x bwh info live](#x-bwh-info-live) | Ver información del VPS en ejecución |
| [x bwh info availableos](#x-bwh-info-availableos) | Obtener información sobre los sistemas VPS instalados y disponibles |
| [x bwh info auditlog](#x-bwh-info-auditlog) | Devuelve una matriz con el registro de auditoría detallado que se muestra en Audit Log en KiwiVM. |
| [x bwh info ratelimit](#x-bwh-info-ratelimit) | Cuando realiza demasiadas llamadas a la API en poco tiempo, la API de KiwiVM puede comenzar a descartar sus solicitudes durante unos minutos. Esta llamada permite supervisar este asunto. |
| [x bwh info rawusagestats](#x-bwh-info-rawusagestats) | Devuelve una matriz bidimensional con las estadísticas de uso detalladas que se muestran en Detailed Statistics en KiwiVM. |
| [x bwh info suspensiondetails](#x-bwh-info-suspensiondetails) | Recuperar información relacionada con suspensiones del servicio. |
| [x bwh info brief](#x-bwh-info-brief) | informe breve del uso de datos y del próximo reinicio |


### x bwh info get

Obtener información del VPS


- **Uso**:

```sh
x bwh info get
```

### x bwh info live

Ver información del VPS en ejecución


- **Uso**:

```sh
x bwh info live
```

### x bwh info availableos

Obtener información sobre los sistemas VPS instalados y disponibles


- **Uso**:

```sh
x bwh info availableos
```

### x bwh info auditlog

Devuelve una matriz con el registro de auditoría detallado que se muestra en Audit Log en KiwiVM.


- **Uso**:

```sh
x bwh info auditlog
```

### x bwh info ratelimit

Cuando realiza demasiadas llamadas a la API en poco tiempo, la API de KiwiVM puede comenzar a descartar sus solicitudes durante unos minutos. Esta llamada permite supervisar este asunto.


- **Uso**:

```sh
x bwh info ratelimit
```

### x bwh info rawusagestats

Devuelve una matriz bidimensional con las estadísticas de uso detalladas que se muestran en Detailed Statistics en KiwiVM.


- **Uso**:

```sh
x bwh info rawusagestats
```

### x bwh info suspensiondetails

Recuperar información relacionada con suspensiones del servicio.


- **Uso**:

```sh
x bwh info suspensiondetails
```

### x bwh info brief

informe breve del uso de datos y del próximo reinicio


- **Uso**:

```sh
x bwh info brief
```