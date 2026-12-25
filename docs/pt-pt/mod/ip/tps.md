---
url: /pt-pt/mod/ip/tps.md
---
# x ip tps

Descobrir portas usando pedidos tcp em paralelo

## Exemplos

Analisa o host local à procura de portas abertas no intervalo 1-10000, equivalente a 'x ip tps'

```sh
x ip tps
```

Analisa o host local à procura de portas abertas no intervalo 1-65535, equivalente a 'x ip tps'

```sh
x ip tps -a
```

Analisa bing.com à procura de portas abertas no intervalo 1-10000

```sh
x ip tps bing.com
```

Analisa o host local à procura de portas abertas no intervalo 10000-20000

```sh
x ip tps 127.0.0.1 10000-20000
```

Analisa o host local à procura de portas abertas ímpares no intervalo 1-10000, portas abertas no intervalo 30000-40000 e a porta 55555.

```sh
x ip tps 127.0.0.1 1-10000:2 30000-40000 55555
```

## Utilização

```sh
x ip tps|tcp-portscan [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-a` | Analisa todas as portas (1-65535) |
| `-c` | concorrência máxima, a predefinição é 10000; esta é apenas a concorrência máxima, a concorrência real aumentará consoante as condições da rede |
| `-t`, `--timeout` | tempo limite, a predefinição é 0.5s para endereços de rede não internos e 0.1s para endereços de rede internos |
| `-r`, `--retry` | tentativas, a predefinição é 0 vezes |
