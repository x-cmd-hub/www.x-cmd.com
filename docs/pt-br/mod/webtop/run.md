---
url: /pt-br/mod/webtop/run.md
---
# x webtop run

Criar e executar um novo contêiner a partir de uma imagem webtop

## Exemplo

Criar um contêiner de sistema desktop ubuntu-kde a partir de uma imagem webtop

```sh
x webtop container run ubuntu-kde
```

Criar um contêiner ubuntu-kde e definir 007 como sufixo do contêiner

```sh
x webtop container run --name 007 ubuntu-kde
```

Criar um contêiner ubuntu-kde e configurá-lo para usar a porta 40001

```sh
x webtop container run -p 40001 ubuntu-kde
```

## Uso

```sh
x webtop run <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem webtop |
