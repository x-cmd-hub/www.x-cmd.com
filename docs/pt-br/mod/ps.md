---
url: /pt-br/mod/ps.md
---
# x ps

Visualizador de status de processos PS para exibir informações sobre processos em execução.

Suporta visualização interativa, vários formatos de saída (CSV, JSON, TSV) e mais.

## Exemplo

Exemplo: exibir processos com o aplicativo csv interativo

```sh
x ps
```

Exemplo: exibir processos interativamente usando fzf

```sh
x ps fz
```

Exemplo: obter o horário de início do processo atual

```sh
x ps stime
```

Exemplo: obter o horário de início do PID 1234

```sh
x ps stime 1234
```

Exemplo: saída no formato CSV

```sh
x ps --csv
```

Exemplo: converter dados do ps para o formato JSON

```sh
ps -ef | x ps --tojson
```

Exemplo: exibir informações de processos no formato JSON

```sh
x ps --json
```

Exemplo: converter a saída de ps aux para CSV

```sh
ps aux | x ps --tocsv
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ps fz](/pt-br/mod/ps/fz.md) | Exibir processos interativamente usando fzf |
| [x ps stime](/pt-br/mod/ps/stime.md) | Obter o horário de início do processo como registro de data/hora |
| [x ps tree](/pt-br/mod/ps/tree.md) | Exibir a árvore de processos usando travessia BFS.

Suporta vários formatos de saída e pode detectar automaticamente com base no stdout. |
| [x ps monitor](/pt-br/mod/ps/monitor.md) | Consulta a cada segundo o uso de CPU/memória de um único PID e emite um resumo YAML com min/max/avg de cpu, rss_kb, threads e (no Linux) children. A contagem padrão de amostras é 5; passe -c 0 para executar continuamente até Ctrl-C ou o PID terminar. |
| [x ps --tocsv](/pt-br/mod/ps/--tocsv.md) | Converter dados do ps para o formato CSV |
| [x ps --tojson](/pt-br/mod/ps/--tojson.md) | Converter dados do ps para o formato JSON |
