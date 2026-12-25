---
url: /pt-pt/mod/sleep/schd.md
---
# x sleep schd

Agenda a execução de comandos com o intervalo especificado

## Utilização

```sh
x sleep schd [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Intervalo (formato de tempo como 5s, 1m, 2h)<br>`1s` &#124; `5s` &#124; `10s` &#124; `1m` &#124; `5m` ... |
| `#2` | Comando a executar |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-i`, `--interval` | Intervalo entre execuções (predefinição 5s) |
| `-n` | Número de execuções (predefinição 0 = infinito) |
