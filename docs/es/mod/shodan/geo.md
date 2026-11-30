---
url: /es/mod/shodan/geo.md
---
# x shodan geo

Enviar pings o solicitudes DNS desde servidores en la nube ubicados en distintas regiones geográficas.

## Ejemplos

Consultas de ping a los hosts objetivo 8.8.8.8 desde múltiples ubicaciones geográficas

```sh
x shodan geo ping 8.8.8.8
```

Consultas de ping a los hosts objetivo 8.8.8.8 desde múltiples ubicaciones geográficas

```sh
x shodan geo geoping 8.8.8.8
```

Consultas DNS al host objetivo google.com desde múltiples ubicaciones geográficas

```sh
x shodan geo dns google.com
```

Consultas DNS al host objetivo google.com en la nube

```sh
x shodan geo dns1 google.com
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan geo ping](#x-shodan-geo-ping) | Hacer ping al host objetivo desde múltiples ubicaciones geográficas (probablemente esta API no funcione) |
| [x shodan geo geoping](#x-shodan-geo-geoping) | Hacer ping al host objetivo desde múltiples ubicaciones geográficas |
| [x shodan geo dns](#x-shodan-geo-dns) | Ejecutar una consulta DNS para el host objetivo en la nube |
| [x shodan geo dns1](#x-shodan-geo-dns1) | Ejecutar una consulta DNS para el host objetivo desde múltiples ubicaciones geográficas |


### x shodan geo ping

Hacer ping al host objetivo desde múltiples ubicaciones geográficas (probablemente esta API no funcione)


- **Uso**:

```sh
x shodan geo ping <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | IP |


### x shodan geo geoping

Hacer ping al host objetivo desde múltiples ubicaciones geográficas


- **Uso**:

```sh
x shodan geo geoping <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | IP |


### x shodan geo dns

Ejecutar una consulta DNS para el host objetivo en la nube


- **Uso**:

```sh
x shodan geo dns <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | dominio |


### x shodan geo dns1

Ejecutar una consulta DNS para el host objetivo desde múltiples ubicaciones geográficas


- **Uso**:

```sh
x shodan geo dns1 <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | dominio |
