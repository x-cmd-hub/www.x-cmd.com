---
url: /pt-pt/mod/shortcut/rename.md
---
# x shortcut rename

Mudar o nome de um atalho

## Exemplos

Mudar o nome do atalho m para mcli

```sh
x shortcut rename m mcli
```

Mudar o nome do atalho m para mcli no sistema darwin

```sh
x shortcut rename --platform darwin m mcli
```

## Utilização

```sh
x shortcut rename [OPTIONS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome original do atalho |
| `#2` | Novo nome do atalho |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--platform` |  | Mudar o nome apenas do atalho de uma plataforma específica |
