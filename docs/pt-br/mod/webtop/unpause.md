---
url: /pt-br/mod/webtop/unpause.md
---
# x webtop unpause

Retomar os processos no contêiner webtop

## Exemplo

Retomar todos os processos no contêiner x-webtop-40000

```sh
x webtop container unpause x-webtop-40000
```

Retomar os processos dentro do contêiner com o ID 1c574bbf68f1

```sh
x webtop container unpause --id 1c574bbf68f1
```

Retomar todos os processos nos contêineres webtop

```sh
x webtop container unpause --all
```

## Uso

```sh
x webtop unpause [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | contêiner |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x webtop unpause --all](#x-webtop-unpause-all) | todos os contêineres webtop |


### x webtop unpause --all

todos os contêineres webtop


- **Uso**:

```sh
x webtop unpause --all|-a
```