---
url: /de/mod/ip/tps.md
---
# x ip tps

Ports mittels paralleler TCP-Anfragen ermitteln

## Beispiele

Lokalen Host nach offenen Ports im Bereich 1-10000 durchsuchen, gleichwertig mit 'x ip tps'

```sh
x ip tps
```

Lokalen Host nach offenen Ports im Bereich 1-65535 durchsuchen, gleichwertig mit 'x ip tps'

```sh
x ip tps -a
```

bing.com nach offenen Ports im Bereich 1-10000 durchsuchen

```sh
x ip tps bing.com
```

Lokalen Host nach offenen Ports im Bereich 10000-20000 durchsuchen

```sh
x ip tps 127.0.0.1 10000-20000
```

Den lokalen Host nach offenen ungeraden Ports im Bereich 1-10000, offenen Ports im Bereich 30000-40000 und dem Port 55555 durchsuchen.

```sh
x ip tps 127.0.0.1 1-10000:2 30000-40000 55555
```

## Verwendung

```sh
x ip tps|tcp-portscan [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-a` | Alle Ports (1-65535) scannen |
| `-c` | maximale Parallelität, Standard ist 10000; dies ist nur die maximale Parallelität, die tatsächliche Parallelität steigt je nach Netzwerkbedingungen an |
| `-t`, `--timeout` | Zeitüberschreitung, Standard ist 0,5s für nicht interne Netzwerkadressen und 0,1s für interne Netzwerkadressen |
| `-r`, `--retry` | Wiederholungsversuche, Standard ist 0 Mal |
