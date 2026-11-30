---
url: /es/mod/gh/codeurl.md
---
# x gh codeurl

Obtener la URL de origen de GitHub

## Ejemplos

Obtener la URL del archivo sin procesar de README.md para la rama predeterminada del repositorio x-cmd/x-cmd

```sh
x gh codeurl https://github.com/x-cmd/x-cmd
```

Obtener la URL del archivo sin procesar de LICENSE/LICENSE.txt en la rama X del repositorio x-cmd/x-cmd

```sh
x gh codeurl https://github.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

Obtener la URL del archivo sin procesar del artículo wiki GitHub-Actions del repositorio koalaman/shellcheck

```sh
x gh codeurl https://github.com/koalaman/shellcheck/wiki/GitHub-Actions
```

## Uso

```sh
x gh codeurl <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | La dirección del recurso que comienza con https://github.com |
