---
url: /pt-pt/mod/shortcut/unset.md
---
# x shortcut unset

Eliminar um atalho

## Exemplos

Eliminar o atalho chamado mac

```sh
x shortcut unset mac
```

Eliminar o atalho m no sistema darwin

```sh
x shortcut unset --platform darwin m
```

Eliminar todos os atalhos cujo campo x-cmd seja igual a mac

```sh
x shortcut unset --by x-cmd mac
```

Eliminar todos os atalhos que apontam para `ls -lah`

```sh
x shortcut unset --by cmd 'ls -lah'
```

Eliminar todos os atalhos na categoria openai

```sh
x shortcut unset --by category openai
```

## Utilização

```sh
x shortcut unset [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--platform` |  | Eliminar apenas a configuração de atalhos de uma plataforma específica |
| `--by` |  | Pesquisar e eliminar pelo campo especificado |
