---
url: /pt-pt/mod/ps/monitor.md
---
# x ps monitor

Consulta a cada segundo a utilização de CPU/memória de um único PID e emite um resumo YAML com min/max/avg de cpu, rss_kb, threads e (no Linux) children. A contagem predefinida de amostras é 5; passa -c 0 para executar continuamente até Ctrl-C ou até o PID terminar.

## Exemplos

Exemplo: monitorizar o PID 1234, 5 amostras por defeito

```sh
x ps monitor 1234
```

Exemplo: 60 amostras (cerca de 1 minuto)

```sh
x ps monitor --count 60 1234
```

Exemplo: Executar continuamente, Ctrl-C para sair

```sh
x ps monitor --count 0 1234
```

## Utilização

```sh
x ps monitor <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do processo de destino |
