---
url: /pt-pt/mod/webtop/stop.md
---
# x webtop stop

Parar o contentor webtop

## Exemplos

Parar o contentor chamado x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Parar o contentor com o nome de sufixo 40000

```sh
x webtop container stop 40000
```

Parar o contentor com o ID 1c574bbf68f1

```sh
x webtop container stop --id 1c574bbf68f1
```

Parar todos os contentores webtop

```sh
x webtop container stop --all
```

## Utilização

```sh
x webtop stop [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | contentor |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x webtop stop --all](#x-webtop-stop-all) | Parar todos os contentores webtop |


### x webtop stop --all

Parar todos os contentores webtop


- **Utilização**:

```sh
x webtop stop --all|-a
```