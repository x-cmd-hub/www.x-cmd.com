---
url: /es/mod/winget/proxy.md
---
# x winget proxy

Mostrar o cambiar el proxy actual que usa winget

## Ejemplos

Establecer el proxy que usa winget

```sh
x winget proxy use http://127.0.0.1:8234
```

Establecer un proxy temporal válido solo para el shell actual (con prioridad sobre use)

```sh
x winget proxy try http://127.0.0.1:8234
```

## Uso

```sh
x winget proxy
```