---
url: /pt-br/mod/abox/pause.md
---
# x abox pause

Pausar o contêiner abox especificado


::: tip Pausar um contêiner congela seus processos sem interrompê-lo.
Se nenhum nome de contêiner for especificado, o contêiner chamado "abox-0" é pausado por padrão.
:::


## Exemplo

Pausar o contêiner padrão

```sh
x abox pause
```

Pausar o contêiner chamado mybox

```sh
x abox pause mybox
```

## Uso

```sh
x abox pause <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contêiner (opcional, padrão abox-0) |
