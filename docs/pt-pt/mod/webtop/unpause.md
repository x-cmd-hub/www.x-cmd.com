---
url: /pt-pt/mod/webtop/unpause.md
---
# x webtop unpause

Retomar os processos no contentor webtop

## Exemplos

Retomar todos os processos no contentor x-webtop-40000

```sh
x webtop container unpause x-webtop-40000
```

Retomar os processos dentro do contentor com o ID 1c574bbf68f1

```sh
x webtop container unpause --id 1c574bbf68f1
```

Retomar todos os processos nos contentores webtop

```sh
x webtop container unpause --all
```

## Utilização

```sh
x webtop unpause [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | contentor |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x webtop unpause --all](#x-webtop-unpause-all) | todos os contentores webtop |


### x webtop unpause --all

todos os contentores webtop


- **Utilização**:

```sh
x webtop unpause --all|-a
```