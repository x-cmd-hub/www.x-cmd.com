---
url: /pt-br/mod/shortcut/disable.md
---
# x shortcut disable

Desabilitar atalhos

## Exemplo

Desabilitar o atalho chamado mac

```sh
x shortcut disable mac
```

Desabilitar o atalho m no sistema darwin

```sh
x shortcut disable --platform darwin m
```

Desabilitar os atalhos cujo campo word seja igual a m

```sh
x shortcut disable --by word m
```

Desabilitar todos os atalhos cujo campo x-cmd seja igual a mac

```sh
x shortcut disable --by x-cmd mac
```

Desabilitar todos os atalhos que apontam para `ls -lah`

```sh
x shortcut disable --by cmd 'ls -lah'
```

Desabilitar todos os atalhos na categoria openai

```sh
x shortcut disable --by category openai
```

## Uso

```sh
x shortcut disable [OPTIONS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--platform` |  | Desabilitar apenas os atalhos de uma plataforma específica |
| `--by` |  | Desabilitar em lote pelo campo especificado |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shortcut disable --set](#x-shortcut-disable-set) | Desabilitar e definir o atalho (executar set se não encontrado) |


### x shortcut disable --set

Desabilitar e definir o atalho (executar set se não encontrado)


- **Uso**:

```sh
x shortcut disable --set
```