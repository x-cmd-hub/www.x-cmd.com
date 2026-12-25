---
url: /pt-pt/mod/env/gc.md
---
# x env gc

Desinstala o pacote especificado (se existir) sem afetar pacotes ativos ou dependências e, em seguida, remove pacotes órfãos para libertar espaço em disco.

## Exemplos

Seleção interativa do pacote pkg especificado para recolha de lixo

```sh
x env gc
```

Remover yq, jq e apagar outros pacotes recicláveis. q

```sh
x env gc yq jq
```

## Utilização

```sh
x env gc|cleanup [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--force` | Forçar a execução do mecanismo de reciclagem |
