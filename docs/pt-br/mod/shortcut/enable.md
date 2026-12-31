---
url: /pt-br/mod/shortcut/enable.md
---
# x shortcut enable

Habilitar atalhos

## Exemplo

Habilitar o atalho chamado mac

```sh
x shortcut enable mac
```

Habilitar o atalho m no sistema darwin

```sh
x shortcut enable --platform darwin m
```

Habilitar todos os atalhos cujo campo x-cmd seja igual a mac

```sh
x shortcut enable --by x-cmd mac
```

Habilitar todos os atalhos na categoria openai

```sh
x shortcut enable --by category openai
```

## Uso

```sh
x shortcut enable [OPTIONS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--platform` |  | Habilitar apenas os atalhos de uma plataforma específica |
| `--by` |  | Habilitar em lote pelo campo especificado |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shortcut enable --set](#x-shortcut-enable-set) | Habilitar e definir o atalho (executar set se não encontrado) |


### x shortcut enable --set

Habilitar e definir o atalho (executar set se não encontrado)


- **Uso**:

```sh
x shortcut enable --set
```