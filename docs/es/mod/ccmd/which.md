---
url: /es/mod/ccmd/which.md
---
# x ccmd which

Ver la ruta del archivo de caché para el comando especificado

## Ejemplos

Ejemplo: ver la ruta de caché del comando curl

```sh
x ccmd which curl
```

Ejemplo: ver la ruta de caché de un comando con argumentos

```sh
x ccmd which "curl https://api.example.com"
```

## Uso

```sh
x ccmd which <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Comando y argumentos para consultar la ruta de caché |
