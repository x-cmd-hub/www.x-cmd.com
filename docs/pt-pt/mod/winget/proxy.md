---
url: /pt-pt/mod/winget/proxy.md
---
# x winget proxy

Mostrar ou alterar o proxy atual usado pelo winget

## Exemplos

Definir o proxy usado pelo winget

```sh
x winget proxy use http://127.0.0.1:8234
```

Definir um proxy temporário válido apenas para o shell atual (prioridade sobre use)

```sh
x winget proxy try http://127.0.0.1:8234
```

## Utilização

```sh
x winget proxy
```