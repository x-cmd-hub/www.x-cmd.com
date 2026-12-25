---
url: /pt-pt/mod/webtop/run.md
---
# x webtop run

Criar e executar um novo contentor a partir de uma imagem webtop

## Exemplos

Criar um contentor de sistema desktop ubuntu-kde a partir de uma imagem webtop

```sh
x webtop container run ubuntu-kde
```

Criar um contentor ubuntu-kde e definir 007 como sufixo do contentor

```sh
x webtop container run --name 007 ubuntu-kde
```

Criar um contentor ubuntu-kde e configurá-lo para usar a porta 40001

```sh
x webtop container run -p 40001 ubuntu-kde
```

## Utilização

```sh
x webtop run <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem webtop |
