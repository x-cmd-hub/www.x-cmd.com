---
url: /pt-pt/mod/shortcut/enable.md
---
# x shortcut enable

Ativar atalhos

## Exemplos

Ativar o atalho chamado mac

```sh
x shortcut enable mac
```

Ativar o atalho m no sistema darwin

```sh
x shortcut enable --platform darwin m
```

Ativar todos os atalhos cujo campo x-cmd seja igual a mac

```sh
x shortcut enable --by x-cmd mac
```

Ativar todos os atalhos na categoria openai

```sh
x shortcut enable --by category openai
```

## Utilização

```sh
x shortcut enable [OPTIONS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--platform` |  | Ativar apenas os atalhos de uma plataforma específica |
| `--by` |  | Ativar em lote pelo campo especificado |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shortcut enable --set](#x-shortcut-enable-set) | Ativar e definir o atalho (executar set se não for encontrado) |


### x shortcut enable --set

Ativar e definir o atalho (executar set se não for encontrado)


- **Utilização**:

```sh
x shortcut enable --set
```