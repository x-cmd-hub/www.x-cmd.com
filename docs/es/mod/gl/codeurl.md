---
url: /es/mod/gl/codeurl.md
---
# x gl codeurl

Obtener la URL de origen de GitLab

## Ejemplos

Obtener la URL del archivo sin procesar de README.md de la rama por defecto del repositorio x-cmd/x-cmd

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd
```

Obtener la URL del archivo sin procesar de LICENSE/LICENSE.txt en la rama X del repositorio x-cmd/x-cmd

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## Uso

```sh
x gl codeurl <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | La dirección del recurso que comienza con https://gitlab.com |
