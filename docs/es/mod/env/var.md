---
url: /es/mod/env/var.md
---
# x env var

Hacer una copia de seguridad o recuperar el entorno

## Ejemplos

Restaurar las variables de entorno HELLO de la copia de seguridad

```sh
x env var recover HELLO
```

Restaurar el entorno registrado por todas las variables

```sh
x env var recoverall
```

Registrar el PATH del node actual y de java en las variables np y jp; Copia de seguridad del entorno de node

```sh
np=<node_PATH>; jp=<java_PATH> x env var backup np jp
```

Restaurar el entorno registrado en las variables np y jp

```sh
x env var recover np jp
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x env var backup](#x-env-var-backup) | Copia de seguridad de las variables de entorno |
| [x env var get_backup](#x-env-var-get-backup) | Ver los valores de las variables de entorno respaldadas |


### x env var backup

Copia de seguridad de las variables de entorno


- **Uso**:

```sh
x env var backup
```

### x env var get_backup

Ver los valores de las variables de entorno respaldadas


- **Uso**:

```sh
x env var get_backup
```