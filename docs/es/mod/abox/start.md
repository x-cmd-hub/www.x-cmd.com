---
url: /es/mod/abox/start.md
---
# x abox start

Iniciar un contenedor abox nuevo


::: tip Si no se especifica un nombre de contenedor, se usa "abox-0" de forma predeterminada.
Al usar --pass o --key, es obligatorio indicar --port.
:::


## Ejemplos

Iniciar el contenedor con clave pública SSH y mapeo de puertos

```sh
x abox start --key <ssh-pubkey-file> --port 2222
```

Eliminar el contenedor predeterminado

```sh
x abox rm
```

Iniciar el contenedor predeterminado (sin SSH)

```sh
x abox start
```

Iniciar el contenedor con contraseña aleatoria y conectarse por SSH (consulta la contraseña en la salida de inicio)

```sh
x abox start --pass - --port 2222 && ssh -p 2222 ai@localhost
```

Iniciar el contenedor llamado mybox con clave pública SSH y conectarse con la clave privada correspondiente

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2223 -n mybox && ssh -p 2223 -i ~/.ssh/id_rsa ai@localhost
```

Iniciar el contenedor compartiendo el Docker del host (los comandos docker funcionan directamente dentro del contenedor)

```sh
x abox start --dind
```

## Uso

```sh
x abox start [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--key` |  | Ruta del archivo de clave pública SSH (requiere --port) |
| `--pass` |  | Contraseña SSH (requiere --port, usa "-" para generar una contraseña aleatoria automáticamente) |
| `--port`, `-p` |  | Mapeo de puertos SSH (puerto del host) |
| `--name`, `-n` |  | Nombre del contenedor |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--dind` | Montar el socket Docker del host para poder usar el Docker del host dentro del contenedor (igual que x docker run --dind) |
