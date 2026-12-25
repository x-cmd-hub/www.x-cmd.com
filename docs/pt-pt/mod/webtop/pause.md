---
url: /pt-pt/mod/webtop/pause.md
---
# x webtop pause

Pausar todos os processos no contentor webtop

## Exemplos

Pausar todos os processos no contentor x-webtop-40000

```sh
x webtop container pause x-webtop-40000
```

Pausar os processos dentro do contentor com o ID 1c574bbf68f1

```sh
x webtop container pause --id 1c574bbf68f1
```

Pausar todos os processos nos contentores webtop

```sh
x webtop container pause --all
```

## Utilização

```sh
x webtop pause [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | contentor |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x webtop pause --all](#x-webtop-pause-all) | todos os contentores webtop |


### x webtop pause --all

todos os contentores webtop


- **Utilização**:

```sh
x webtop pause --all|-a
```