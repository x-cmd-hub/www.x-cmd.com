---
url: /pt-br/mod/webtop/pause.md
---
# x webtop pause

Pausar todos os processos no contêiner webtop

## Exemplo

Pausar todos os processos no contêiner x-webtop-40000

```sh
x webtop container pause x-webtop-40000
```

Pausar os processos dentro do contêiner com o ID 1c574bbf68f1

```sh
x webtop container pause --id 1c574bbf68f1
```

Pausar todos os processos nos contêineres webtop

```sh
x webtop container pause --all
```

## Uso

```sh
x webtop pause [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | contêiner |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x webtop pause --all](#x-webtop-pause-all) | todos os contêineres webtop |


### x webtop pause --all

todos os contêineres webtop


- **Uso**:

```sh
x webtop pause --all|-a
```