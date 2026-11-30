---
url: /es/mod/cb/codeurl.md
---
# x cb codeurl

Obtener la URL de origen de Codeberg

## Ejemplos

Obtener la URL del archivo raw de README.md de la rama por defecto del repositorio x-cmd/x-cmd

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd
```

Obtener la URL del archivo raw de LICENSE/LICENSE.txt en la rama X del repositorio x-cmd/x-cmd

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## Uso

```sh
x cb codeurl <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | La dirección del recurso que comienza con https://codeberg.org |
