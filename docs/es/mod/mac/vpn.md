---
url: /es/mod/mac/vpn.md
---
# x mac vpn

Gestionar conexiones VPN

## Ejemplos

Listar todas las conexiones VPN disponibles

```sh
x mac vpn ls
```

Iniciar la conexión VPN llamada MyVPN

```sh
x mac vpn start MyVPN
```

Detener la conexión VPN llamada MyVPN

```sh
x mac vpn stop MyVPN
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac vpn ls](#x-mac-vpn-ls) | Listar las conexiones VPN disponibles |
| [x mac vpn status](#x-mac-vpn-status) | Comprobar el estado de una conexión VPN especificada |
| [x mac vpn show](#x-mac-vpn-show) | Mostrar la configuración de una conexión VPN especificada |
| [x mac vpn start](#x-mac-vpn-start) | Iniciar una conexión VPN especificada |
| [x mac vpn stop](#x-mac-vpn-stop) | Detener una conexión VPN especificada |


### x mac vpn ls

Listar las conexiones VPN disponibles


- **Uso**:

```sh
x mac vpn ls
```

### x mac vpn status

Comprobar el estado de una conexión VPN especificada


- **Uso**:

```sh
x mac vpn status <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de VPN |


### x mac vpn show

Mostrar la configuración de una conexión VPN especificada


- **Uso**:

```sh
x mac vpn show <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de VPN |


### x mac vpn start

Iniciar una conexión VPN especificada


- **Uso**:

```sh
x mac vpn start <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de VPN |


### x mac vpn stop

Detener una conexión VPN especificada


- **Uso**:

```sh
x mac vpn stop <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de VPN |
