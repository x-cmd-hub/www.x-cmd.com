---
url: /es/mod/ssh.md
---
# x ssh

Proporciona conexiones SSH mejoradas con despliegue de la herramienta x-cmd en hosts remotos.

## Ejemplos

Ejemplo: desplegar la herramienta x-cmd en un host remoto

```sh
x ssh setup user@hostname
```

## Uso

```sh
x ssh [SUB_COMMAND] <#1> <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Host |
| `#n` | extiende el subcomando u opciones de `ssh` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ssh setup](/es/mod/ssh/setup.md) | Desplegar la herramienta x-cmd en un host remoto |
