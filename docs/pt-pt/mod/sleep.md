---
url: /pt-pt/mod/sleep.md
---
# x sleep

Pausa a execução durante um tempo especificado ou agenda tarefas periódicas.

Suporta formatos de tempo legíveis como 1s, 1m, 1h, 1d.

Também fornece beacon para a saída periódica de carimbos de data/hora e schd para a execução programada de comandos.


::: tip Formatos de tempo: s (segundos), m (minutos), h (horas), d (dias)
Exemplos: 30s, 5m, 2h, 1d
:::


## Exemplos

Exemplo: pausar durante 5 segundos

```sh
x sleep 5s
```

Exemplo: pausar durante 30 segundos

```sh
x sleep 30s
```

Exemplo: pausar durante 1 minuto

```sh
x sleep 1m
```

Exemplo: pausar durante 1 minuto e depois executar o comando

```sh
x sleep 1m echo "Hello"
```

Exemplo: pausar durante 5 minutos

```sh
x sleep 5m
```

Exemplo: pausar durante 1 hora

```sh
x sleep 1h
```

Exemplo: pausar durante 2 horas

```sh
x sleep 2h
```

Exemplo: pausar durante 1 dia

```sh
x sleep 1d
```

Exemplo: pausar durante um tempo composto (1 hora 30 minutos)

```sh
x sleep 1h 30m
```

Exemplo: apresentar um carimbo de data/hora a cada 5 segundos (ciclo infinito)

```sh
x sleep beacon
```

Exemplo: apresentar um carimbo de data/hora a cada segundo

```sh
x sleep beacon 1s
```

Exemplo: apresentar um carimbo de data/hora a cada 10 segundos

```sh
x sleep beacon 10s
```

Exemplo: apresentar um carimbo de data/hora a cada minuto

```sh
x sleep beacon 1m
```

Exemplo: executar o comando a cada 5 segundos (infinito)

```sh
x sleep schd -i 5s echo "tick"
```

Exemplo: executar o comando a cada 5 segundos, 10 vezes

```sh
x sleep schd -i 5s -n 10 echo "tick"
```

Exemplo: executar ls a cada minuto (infinito)

```sh
x sleep schd -i 1m -- ls -la
```

Exemplo: executar os testes a cada 10 segundos, 5 vezes

```sh
x sleep schd -i 10s -n 5 -- make test
```

Exemplo: executar o script de cópia de segurança a cada hora

```sh
x sleep schd -i 1h -- backup.sh
```

Exemplo: pausar e depois encadear com outro comando

```sh
x sleep 5s && echo "Done"
```

Exemplo: usar num ciclo com contador

```sh
for i in 1 2 3; do x sleep 1s; echo $i; done
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x sleep beacon](/pt-pt/mod/sleep/beacon.md) | Apresenta carimbos de data/hora periodicamente (ciclo infinito, usa Ctrl-C para parar) |
| [x sleep schd](/pt-pt/mod/sleep/schd.md) | Agenda a execução de comandos com o intervalo especificado |
