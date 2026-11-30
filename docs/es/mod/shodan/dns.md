---
url: /es/mod/shodan/dns.md
---
# x shodan dns

Ver DNS

## Ejemplos

Obtener todos los subdominios y otros registros DNS de shodan.io

```sh
x shodan dns domain shodan.io
```

Encontrar los nombres de host definidos en la lista de direcciones IP para 8.8.8.8

```sh
x shodan dns rev 8.8.8.8
```

Encontrar las direcciones IP de los nombres de host proporcionados google.com y facebook.com

```sh
x shodan dns res google.com facebook.com
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan dns domain](#x-shodan-dns-domain) | Obtén todos los subdominios y otras entradas DNS del dominio dado. Usa 1 crédito de consulta por búsqueda. |
| [x shodan dns resolve](#x-shodan-dns-resolve) | Consultar la dirección IP de la lista de nombres de host proporcionada |
| [x shodan dns reverse](#x-shodan-dns-reverse) | Consultar los nombres de host definidos para la lista de direcciones IP proporcionada |


### x shodan dns domain

Obtén todos los subdominios y otras entradas DNS del dominio dado. Usa 1 crédito de consulta por búsqueda.


- **Uso**:

```sh
x shodan dns domain|d <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Proporciona un dominio |


### x shodan dns resolve

Consultar la dirección IP de la lista de nombres de host proporcionada


- **Uso**:

```sh
x shodan dns resolve|res <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Proporciona uno o más nombres de host (p. ej. google.com facebook.com) |


### x shodan dns reverse

Consultar los nombres de host definidos para la lista de direcciones IP proporcionada


- **Uso**:

```sh
x shodan dns reverse|rev <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Proporciona una o más IP (p. ej. 8.8.8.8 1.1.1.1) |
