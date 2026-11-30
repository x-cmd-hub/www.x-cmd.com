---
url: /es/mod/docker/run.md
---
# x docker run

Crear y ejecutar un nuevo contenedor a partir de una imagen

## Uso

```sh
x docker run [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | imagen |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--dind` | El contenedor se montó con `/var/run/docker.sock`, lo que le otorga control sobre el demonio de Docker. |
| `--pwd` | El directorio actual se montó en el directorio `/p` del contenedor. |
| `--home` | El directorio home se montó en el directorio `/h` del contenedor. |
| `-x` | Instalar x-cmd en un contenedor nuevo |
