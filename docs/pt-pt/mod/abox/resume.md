---
url: /pt-pt/mod/abox/resume.md
---
# x abox resume

Retomar o contentor abox especificado


::: tip Retoma um contentor em pausa e continua os seus processos.
Se não for especificado nenhum nome de contentor, é retomado por defeito o contentor chamado "abox-0".
:::


## Exemplos

Retomar o contentor predefinido

```sh
x abox resume
```

Retomar o contentor chamado mybox

```sh
x abox resume mybox
```

## Utilização

```sh
x abox resume <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contentor (opcional, predefinição abox-0) |
