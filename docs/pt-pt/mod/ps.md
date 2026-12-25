---
url: /pt-pt/mod/ps.md
---
# x ps

Visualizador de estado de processos PS para apresentar informações sobre processos em execução.

Suporta visualização interativa, vários formatos de saída (CSV, JSON, TSV) e mais.

## Exemplos

Exemplo: apresentar processos com a aplicação csv interativa

```sh
x ps
```

Exemplo: apresentar processos interativamente usando fzf

```sh
x ps fz
```

Exemplo: obter a hora de início do processo atual

```sh
x ps stime
```

Exemplo: obter a hora de início do PID 1234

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

Exemplo: apresentar informações de processos no formato JSON

```sh
x ps --json
```

Exemplo: converter a saída de ps aux para CSV

```sh
ps aux | x ps --tocsv
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ps fz](/pt-pt/mod/ps/fz.md) | Apresentar processos interativamente usando fzf |
| [x ps stime](/pt-pt/mod/ps/stime.md) | Obter a hora de início do processo como carimbo de data/hora |
| [x ps tree](/pt-pt/mod/ps/tree.md) | Apresentar a árvore de processos usando travessia BFS.

Suporta vários formatos de saída e pode detetar automaticamente com base no stdout. |
| [x ps monitor](/pt-pt/mod/ps/monitor.md) | Consulta a cada segundo a utilização de CPU/memória de um único PID e emite um resumo YAML com min/max/avg de cpu, rss_kb, threads e (no Linux) children. A contagem predefinida de amostras é 5; passa -c 0 para executar continuamente até Ctrl-C ou até o PID terminar. |
| [x ps --tocsv](/pt-pt/mod/ps/--tocsv.md) | Converter dados do ps para o formato CSV |
| [x ps --tojson](/pt-pt/mod/ps/--tojson.md) | Converter dados do ps para o formato JSON |
