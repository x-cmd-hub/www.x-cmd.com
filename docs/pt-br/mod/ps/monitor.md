---
url: /pt-br/mod/ps/monitor.md
---
# x ps monitor

Consulta a cada segundo o uso de CPU/memória de um único PID e emite um resumo YAML com min/max/avg de cpu, rss_kb, threads e (no Linux) children. A contagem padrão de amostras é 5; passe -c 0 para executar continuamente até Ctrl-C ou o PID terminar.

## Exemplo

Exemplo: monitorar o PID 1234, 5 amostras por padrão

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

## Uso

```sh
x ps monitor <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do processo de destino |
