---
url: /es/mod/mac/proxy.md
---
# x mac proxy

Gestionar la configuración del proxy de la red Wi-Fi. Atajo de 'x mac wifi proxy'.

## Ejemplos

Ver el estado actual del proxy de la red Wi-Fi

```sh
m proxy
```

Activar el proxy de la red Wi-Fi y establecer el proxy en 127.0.0.1:8080

```sh
m proxy enable 127.0.0.1:8080
```

Activar el proxy de la red Wi-Fi y establecer el proxy en 127.0.0.1:8080

```sh
m proxy enable 8080
```

Desactivar el proxy de la red Wi-Fi

```sh
m proxy disable
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac proxy status](#x-mac-proxy-status) | Ver el estado actual del proxy de la red Wi-Fi |
| [x mac proxy enable](#x-mac-proxy-enable) | Activar el proxy de la red Wi-Fi y establecer el servidor y el puerto del proxy |
| [x mac proxy disable](#x-mac-proxy-disable) | Desactivar el proxy de la red Wi-Fi |


### x mac proxy status

Ver el estado actual del proxy de la red Wi-Fi


- **Uso**:

```sh
x mac proxy status
```

### x mac proxy enable

Activar el proxy de la red Wi-Fi y establecer el servidor y el puerto del proxy


- **Uso**:

```sh
x mac proxy enable <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El servidor y el puerto del proxy deben tener el formato &lt;server ip&gt;:&lt;port&gt;, o solo &lt;port&gt; |


### x mac proxy disable

Desactivar el proxy de la red Wi-Fi


- **Uso**:

```sh
x mac proxy disable
```