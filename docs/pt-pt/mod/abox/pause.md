---
url: /pt-pt/mod/abox/pause.md
---
# x abox pause

Colocar em pausa o contentor abox especificado


::: tip Colocar um contentor em pausa congela os seus processos sem o parar.
Se não for especificado nenhum nome de contentor, é colocado em pausa por defeito o contentor chamado "abox-0".
:::


## Exemplos

Colocar em pausa o contentor predefinido

```sh
x abox pause
```

Colocar em pausa o contentor chamado mybox

```sh
x abox pause mybox
```

## Utilização

```sh
x abox pause <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contentor (opcional, predefinição abox-0) |
