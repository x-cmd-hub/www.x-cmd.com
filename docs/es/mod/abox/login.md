---
url: /es/mod/abox/login.md
---
# x abox login

Iniciar sesión en el contenedor (iniciar bash)


::: tip Inicia un shell bash en el contenedor para operarlo directamente.
Si no se especifica un nombre de contenedor, se inicia sesión por defecto en el contenedor llamado "abox-0".
:::


## Ejemplos

Iniciar sesión en el contenedor predeterminado

```sh
x abox login
```

Iniciar sesión en el contenedor llamado mybox

```sh
x abox login mybox
```

## Uso

```sh
x abox login <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del contenedor (opcional, por defecto abox-0) |
