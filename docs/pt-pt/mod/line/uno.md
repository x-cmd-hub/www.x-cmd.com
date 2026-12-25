---
url: /pt-pt/mod/line/uno.md
---
# x line uno

Encontrar e imprimir as linhas únicas da entrada padrão, preservando a ordem da primeira ocorrência.

## Exemplos

Processar duas listas de números e uma linha extra e imprimir apenas as linhas que aparecem uma única vez.

```sh
{ seq 1 3; seq 1 3; echo 2; } | x line uno
```

Mostrar os comandos que aparecem uma única vez em /bin ou /usr/bin.

```sh
{ ls /bin /usr/bin; } | x line uno
```

## Utilização

```sh
x line uno
```