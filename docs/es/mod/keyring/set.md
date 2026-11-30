---
url: /es/mod/keyring/set.md
---
# x keyring set

Escribir una contraseña en el llavero; el namespace por defecto es x-cmd-&lt;UID&gt;. Pasa la contraseña por stdin (o con el prompt silencioso de tty)


::: tip
Orden posicional: primero el service, después la contraseña opcional. El namespace ya no es posicional: se indica con `--ns`.
:::


## Ejemplos

Prompt silencioso en tty para la contraseña

```sh
x keyring set github alice
```

Pasar por stdin en un script (prefiere printf, no echo)

```sh
printf '%s' "$pw" | x keyring set github alice
```

Sobrescribir el namespace por defecto para que deploy-bot tenga su propia ranura

```sh
x keyring set --ns deploy-bot github alice
```

## Uso

```sh
x keyring set [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del service |
| `#2` | password (omítelo para leer de stdin / el prompt de tty) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--ns`, `--namespace` | nombre del namespace (por defecto x-cmd-&lt;UID&gt;) |
