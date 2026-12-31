---
url: /pt-br/mod/winget/proxy.md
---
# x winget proxy

Exibir ou alterar o proxy atual usado pelo winget

## Exemplo

Definir o proxy usado pelo winget

```sh
x winget proxy use http://127.0.0.1:8234
```

Definir um proxy temporário válido apenas para o shell atual (prioridade sobre use)

```sh
x winget proxy try http://127.0.0.1:8234
```

## Uso

```sh
x winget proxy
```