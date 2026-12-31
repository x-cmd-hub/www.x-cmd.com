---
url: /pt-br/mod/webtop/stop.md
---
# x webtop stop

Parar o contêiner webtop

## Exemplo

Parar o contêiner chamado x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Parar o contêiner com o nome de sufixo 40000

```sh
x webtop container stop 40000
```

Parar o contêiner com o ID 1c574bbf68f1

```sh
x webtop container stop --id 1c574bbf68f1
```

Parar todos os contêineres webtop

```sh
x webtop container stop --all
```

## Uso

```sh
x webtop stop [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | contêiner |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x webtop stop --all](#x-webtop-stop-all) | Parar todos os contêineres webtop |


### x webtop stop --all

Parar todos os contêineres webtop


- **Uso**:

```sh
x webtop stop --all|-a
```