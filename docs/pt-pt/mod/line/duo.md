---
url: /pt-pt/mod/line/duo.md
---
# x line duo

Encontrar e imprimir as linhas duplicadas da entrada padrão, preservando a ordem da segunda ocorrência. Suporta `-f field` para verificar um campo específico e `-s separator` para um separador de campos personalizado.

## Exemplos

Processar duas listas (1,2,3 e 5,4,3) e imprimir os duplicados (3) na 2ª ocorrência.

```sh
{ seq 1 3; seq 5 -1 3; } | x line duo
```

Mostrar os comandos que aparecem mais de uma vez em /bin e /usr/bin.

```sh
{ ls /bin /usr/bin; } | x line duo
```

## Utilização

```sh
x line duo
```