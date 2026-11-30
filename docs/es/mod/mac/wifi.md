---
url: /es/mod/mac/wifi.md
---
# x mac wifi

Gestión de Wi-Fi

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac wifi scan](#x-mac-wifi-scan) | Explorar todas las interfaces wifi y las redes wifi disponibles cercanas |
| [x mac wifi status](#x-mac-wifi-status) | Obtener el estado de Wi-Fi |
| [x mac wifi enable](#x-mac-wifi-enable) | Activar wifi |
| [x mac wifi disable](#x-mac-wifi-disable) | Desactivar wifi |
| [x mac wifi connect](#x-mac-wifi-connect) | Conectarse a la red wifi especificada |
| [x mac wifi prefer](#x-mac-wifi-prefer) | Wi-Fi preferidos/recordados gestionados |
| [x mac wifi proxy](#x-mac-wifi-proxy) | Gestionar la configuración del proxy de la red Wi-Fi |


### x mac wifi scan

Explorar todas las interfaces wifi y las redes wifi disponibles cercanas


- **Uso**:

```sh
x mac wifi scan
```

### x mac wifi status

Obtener el estado de Wi-Fi


- **Uso**:

```sh
x mac wifi status
```

### x mac wifi enable

Activar wifi


- **Uso**:

```sh
x mac wifi enable
```

### x mac wifi disable

Desactivar wifi


- **Uso**:

```sh
x mac wifi disable
```

### x mac wifi connect

Conectarse a la red wifi especificada


- **Uso**:

```sh
x mac wifi connect <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre wifi |
| `#2` | contraseña wifi |


### x mac wifi prefer

Wi-Fi preferidos/recordados gestionados


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mac wifi prefer ls](#x-mac-wifi-prefer-ls) | Listar las redes wifi preferidas/recordadas |
| [x mac wifi prefer forget](#x-mac-wifi-prefer-forget) | Olvidar la red wifi preferida/recordada |


### x mac wifi prefer ls

Listar las redes wifi preferidas/recordadas


- **Uso**:

```sh
x mac wifi prefer ls
```

### x mac wifi prefer forget

Olvidar la red wifi preferida/recordada


- **Uso**:

```sh
x mac wifi prefer forget <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre wifi |


### x mac wifi proxy

Gestionar la configuración del proxy de la red Wi-Fi


- **Ejemplos**:

Ver el estado actual del proxy de la red Wi-Fi

```sh
x mac wifi proxy
```

Activar el proxy de la red Wi-Fi y establecer el proxy en 127.0.0.1:8080

```sh
x mac wifi proxy enable 127.0.0.1:8080
```

Activar el proxy de la red Wi-Fi y establecer el proxy en 127.0.0.1:8080

```sh
x mac wifi proxy enable 8080
```

Desactivar el proxy de la red Wi-Fi

```sh
x mac wifi proxy disable
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mac wifi proxy status](#x-mac-wifi-proxy-status) | Ver el estado actual del proxy de la red Wi-Fi |
| [x mac wifi proxy enable](#x-mac-wifi-proxy-enable) | Activar el proxy de la red Wi-Fi y establecer el servidor y el puerto del proxy |
| [x mac wifi proxy disable](#x-mac-wifi-proxy-disable) | Desactivar el proxy de la red Wi-Fi |


### x mac wifi proxy status

Ver el estado actual del proxy de la red Wi-Fi


- **Uso**:

```sh
x mac wifi proxy status
```

### x mac wifi proxy enable

Activar el proxy de la red Wi-Fi y establecer el servidor y el puerto del proxy


- **Uso**:

```sh
x mac wifi proxy enable <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El servidor y el puerto del proxy deben tener el formato &lt;server ip&gt;:&lt;port&gt;, o solo &lt;port&gt; |


### x mac wifi proxy disable

Desactivar el proxy de la red Wi-Fi


- **Uso**:

```sh
x mac wifi proxy disable
```