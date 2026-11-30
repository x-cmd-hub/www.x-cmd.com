---
url: /es/mod/ip/cidr.md
---
# x ip cidr

Muestra la información relacionada con CIDR

## Ejemplos

Muestra la información de clase y CIDR para la red 192.168.1.0/24.

```sh
x ip cidr 192.168.1.0/24
```

Muestra la información de clase y CIDR para la red 192.168.1.0/24.

```sh
x ip 192.168.1.0/24
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ip cidr ls](#x-ip-cidr-ls) | Ilustra el uso de los bloques de dirección definidos en RFC 3330 |
| [x ip cidr info](#x-ip-cidr-info) | Muestra los atributos de clasificación de la dirección IP, junto con su dirección de subred y el número de IP dentro de esa subred. |


### x ip cidr ls

Ilustra el uso de los bloques de dirección definidos en RFC 3330


- **Ejemplos**:

Los bloques de dirección definidos en RFC 3330 y sus propósitos se mostraron en una aplicación de tabla interactiva.

```sh
x ip cidr ls
```

Los bloques de dirección definidos en RFC 3330 y sus usos se canalizan a una tubería (con salida automática en formato TSV) y luego awk imprime las columnas 1 y 3.

```sh
x ip cidr ls | awk -F '\t' '{ print $1, $3 }'
```

Los bloques de dirección definidos en RFC 3330 y sus propósitos se mostraron en formato CSV.

```sh
x ip cidr ls --csv
```

- **Uso**:

```sh
x ip cidr ls
```

### x ip cidr info

Muestra los atributos de clasificación de la dirección IP, junto con su dirección de subred y el número de IP dentro de esa subred.


- **Uso**:

```sh
x ip cidr info
```