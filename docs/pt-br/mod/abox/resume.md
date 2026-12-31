---
url: /pt-br/mod/abox/resume.md
---
# x abox resume

Retomar o contêiner abox especificado


::: tip Retoma um contêiner pausado e continua seus processos.
Se nenhum nome de contêiner for especificado, o contêiner chamado "abox-0" é retomado por padrão.
:::


## Exemplo

Retomar o contêiner padrão

```sh
x abox resume
```

Retomar o contêiner chamado mybox

```sh
x abox resume mybox
```

## Uso

```sh
x abox resume <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contêiner (opcional, padrão abox-0) |
