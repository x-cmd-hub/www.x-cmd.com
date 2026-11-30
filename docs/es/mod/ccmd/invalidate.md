---
url: /es/mod/ccmd/invalidate.md
---
# x ccmd invalidate

Invalidar la caché del comando especificado, se regenerará en la próxima ejecución

## Ejemplos

Ejemplo: borrar la caché del comando curl

```sh
x ccmd invalidate curl
```

Ejemplo: borrar la caché de un comando concreto con argumentos

```sh
x ccmd invalidate "curl https://api.example.com"
```

## Uso

```sh
x ccmd invalidate|- <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Comando y argumentos cuya caché se va a invalidar |
