---
url: /pt-br/mod/env/gc.md
---
# x env gc

Desinstala o pacote especificado (se houver) sem afetar pacotes ativos ou dependências e, em seguida, remove pacotes órfãos para liberar espaço em disco.

## Exemplo

Seleção interativa do pacote pkg especificado para coleta de lixo

```sh
x env gc
```

Remover yq, jq e apagar outros pacotes recicláveis. q

```sh
x env gc yq jq
```

## Uso

```sh
x env gc|cleanup [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--force` | Forçar a execução do mecanismo de reciclagem |
