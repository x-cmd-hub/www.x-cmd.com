---
url: /pt-br/mod/shortcut/unset.md
---
# x shortcut unset

Excluir um atalho

## Exemplo

Excluir o atalho chamado mac

```sh
x shortcut unset mac
```

Excluir o atalho m no sistema darwin

```sh
x shortcut unset --platform darwin m
```

Excluir todos os atalhos cujo campo x-cmd seja igual a mac

```sh
x shortcut unset --by x-cmd mac
```

Excluir todos os atalhos que apontam para `ls -lah`

```sh
x shortcut unset --by cmd 'ls -lah'
```

Excluir todos os atalhos na categoria openai

```sh
x shortcut unset --by category openai
```

## Uso

```sh
x shortcut unset [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--platform` |  | Excluir apenas a configuração de atalhos de uma plataforma específica |
| `--by` |  | Pesquisar e excluir pelo campo especificado |
