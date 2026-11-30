---
url: /es/mod/shodan/scan.md
---
# x shodan scan

Gestión de escaneos

## Ejemplos

Obtener la lista de todos los escaneos creados con interfaz interactiva

```sh
x shodan scan ls
```

Obtener la lista de todos los escaneos creados en una tabla de terminal

```sh
x shodan scan ll
```

Obtener información del escaneo según el ID proporcionado.

```sh
x shodan scan info <scan ID>
```

Enumerar todos los puertos que Shodan está rastreando en Internet

```sh
x shodan scan port
```

Enumerar todos los protocolos que se pueden usar al realizar escaneos de Internet bajo demanda mediante Shodan

```sh
x shodan scan protocol
```

Obtener información de los puertos para las direcciones IP 8.8.8.8 y 1.1.1.1 en los puertos 53/dns-udp y 443/https

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Rastrear Internet para el puerto 443 y el protocolo https usando Shodan

```sh
x shodan scan add --protocol https --port 443
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan scan ls](#x-shodan-scan-ls) | Obtener la lista de todos los escaneos creados con interfaz interactiva |
| [x shodan scan ll](#x-shodan-scan-ll) | Obtener la lista de todos los escaneos creados en una tabla de terminal |
| [x shodan scan port](#x-shodan-scan-port) | Enumerar todos los puertos que Shodan está rastreando en Internet |
| [x shodan scan protocol](#x-shodan-scan-protocol) | Enumerar todos los protocolos que se pueden usar al realizar escaneos de Internet bajo demanda mediante Shodan |
| [x shodan scan info](#x-shodan-scan-info) | Obtener información del escaneo según el ID proporcionado. |
| [x shodan scan create](#x-shodan-scan-create) | Solicitar a Shodan que rastree una IP o un bloque de red |
| [x shodan scan add](#x-shodan-scan-add) | Rastrear Internet para un puerto y protocolo específicos usando Shodan |


### x shodan scan ls

Obtener la lista de todos los escaneos creados con interfaz interactiva


- **Uso**:

```sh
x shodan scan ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV en bruto |
| `--app` | Mostrar datos con interfaz interactiva |


### x shodan scan ll

Obtener la lista de todos los escaneos creados en una tabla de terminal


- **Uso**:

```sh
x shodan scan ll
```

### x shodan scan port

Enumerar todos los puertos que Shodan está rastreando en Internet


- **Uso**:

```sh
x shodan scan port
```

### x shodan scan protocol

Enumerar todos los protocolos que se pueden usar al realizar escaneos de Internet bajo demanda mediante Shodan


- **Uso**:

```sh
x shodan scan protocol
```

### x shodan scan info

Obtener información del escaneo según el ID proporcionado.


- **Uso**:

```sh
x shodan scan info
```

### x shodan scan create

Solicitar a Shodan que rastree una IP o un bloque de red


- **Uso**:

```sh
x shodan scan create <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | Proporcionar una IP |


### x shodan scan add

Rastrear Internet para un puerto y protocolo específicos usando Shodan


- **Uso**:

```sh
x shodan scan add [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--protocol` |  | El nombre del protocolo que se debe usar para consultar el puerto |
| `--port` |  | El puerto por el que Shodan debe rastrear Internet. |
