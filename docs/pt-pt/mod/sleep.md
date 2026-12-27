---
url: /pt-pt/mod/sleep.md
---
# x sleep

Pausa a execução por um tempo especificado ou agenda tarefas periódicas.

Suporta formatos de tempo legíveis como 1s, 1m, 1h, 1d.

Também fornece beacon para saída periódica de carimbos de data/hora e schd para execução programada de comandos.


::: tip Formatos de tempo: s (segundos), m (minutos), h (horas), d (dias)
Exemplos: 30s, 5m, 2h, 1d
:::


## Exemplos

Exemplo: pausar por 5 segundos

```sh
x sleep 5s
```

Exemplo: pausar por 30 segundos

```sh
x sleep 30s
```

Exemplo: pausar por 1 minuto

```sh
x sleep 1m
```

Exemplo: pausar por 1 minuto e depois executar o comando

```sh
x sleep 1m echo "Hello"
```

Exemplo: pausar por 5 minutos

```sh
x sleep 5m
```

Exemplo: pausar por 1 hora

```sh
x sleep 1h
```

Exemplo: pausar por 2 horas

```sh
x sleep 2h
```

Exemplo: pausar por 1 dia

```sh
x sleep 1d
```

Exemplo: pausar por tempo composto (1 hora 30 minutos)

```sh
x sleep 1h 30m
```

Exemplo: exibir um carimbo de data/hora a cada 5 segundos (loop infinito)

```sh
x sleep beacon
```

Exemplo: exibir um carimbo de data/hora a cada segundo

```sh
x sleep beacon 1s
```

Exemplo: exibir um carimbo de data/hora a cada 10 segundos

```sh
x sleep beacon 10s
```

Exemplo: exibir um carimbo de data/hora a cada minuto

```sh
x sleep beacon 1m
```

Exemplo: executar o comando a cada 5 segundos (infinito)

```sh
x sleep schd -i 5s echo "tick"
```

Exemplo: executar o comando a cada 5 segundos por 10 vezes

```sh
x sleep schd -i 5s -n 10 echo "tick"
```

Exemplo: executar ls a cada minuto (infinito)

```sh
x sleep schd -i 1m -- ls -la
```

Exemplo: executar os testes a cada 10 segundos por 5 vezes

```sh
x sleep schd -i 10s -n 5 -- make test
```

Exemplo: executar o script de backup a cada hora

```sh
x sleep schd -i 1h -- backup.sh
```

Exemplo: pausar e depois encadear com outro comando

```sh
x sleep 5s && echo "Done"
```

Exemplo: usar em um loop com contador

```sh
for i in 1 2 3; do x sleep 1s; echo $i; done
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x sleep beacon](/pt-pt/mod/sleep/beacon.md) | Exibe carimbos de data/hora periodicamente (loop infinito, use Ctrl-C para parar) |
| [x sleep schd](/pt-pt/mod/sleep/schd.md) | Agenda a execução de comandos com o intervalo especificado |
