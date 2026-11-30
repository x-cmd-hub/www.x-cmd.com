---
url: /es/mod/keyring/get.md
---
# x keyring get

Recuperar del llavero una contraseña ya almacenada

## Ejemplos

el namespace por defecto es x-cmd-&lt;UID&gt;; usa --ns para leer la entrada de otro namespace

```sh
x keyring get --ns alice github
```

## Uso

```sh
x keyring get [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del service |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--ns`, `--namespace` | nombre del namespace (por defecto x-cmd-&lt;UID&gt;) |
