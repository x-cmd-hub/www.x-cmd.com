---
url: /pt-br/mod/shortcut/rename.md
---
# x shortcut rename

Renomear um atalho

## Exemplo

Renomear o atalho m para mcli

```sh
x shortcut rename m mcli
```

Renomear o atalho m para mcli no sistema darwin

```sh
x shortcut rename --platform darwin m mcli
```

## Uso

```sh
x shortcut rename [OPTIONS] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome original do atalho |
| `#2` | Novo nome do atalho |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--platform` |  | Renomear apenas o atalho de uma plataforma específica |
