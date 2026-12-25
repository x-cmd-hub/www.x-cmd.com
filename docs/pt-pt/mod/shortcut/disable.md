---
url: /pt-pt/mod/shortcut/disable.md
---
# x shortcut disable

Desativar atalhos

## Exemplos

Desativar o atalho chamado mac

```sh
x shortcut disable mac
```

Desativar o atalho m no sistema darwin

```sh
x shortcut disable --platform darwin m
```

Desativar os atalhos cujo campo word seja igual a m

```sh
x shortcut disable --by word m
```

Desativar todos os atalhos cujo campo x-cmd seja igual a mac

```sh
x shortcut disable --by x-cmd mac
```

Desativar todos os atalhos que apontam para `ls -lah`

```sh
x shortcut disable --by cmd 'ls -lah'
```

Desativar todos os atalhos na categoria openai

```sh
x shortcut disable --by category openai
```

## Utilização

```sh
x shortcut disable [OPTIONS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--platform` |  | Desativar apenas os atalhos de uma plataforma específica |
| `--by` |  | Desativar em lote pelo campo especificado |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shortcut disable --set](#x-shortcut-disable-set) | Desativar e definir o atalho (executar set se não for encontrado) |


### x shortcut disable --set

Desativar e definir o atalho (executar set se não for encontrado)


- **Utilização**:

```sh
x shortcut disable --set
```