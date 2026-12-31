---
url: /pt-br/mod/ip/tps.md
---
# x ip tps

Descobrir portas usando requisições tcp em paralelo

## Exemplo

Escaneia o host local em busca de portas abertas no intervalo 1-10000, equivalente a 'x ip tps'

```sh
x ip tps
```

Escaneia o host local em busca de portas abertas no intervalo 1-65535, equivalente a 'x ip tps'

```sh
x ip tps -a
```

Escaneia bing.com em busca de portas abertas no intervalo 1-10000

```sh
x ip tps bing.com
```

Escaneia o host local em busca de portas abertas no intervalo 10000-20000

```sh
x ip tps 127.0.0.1 10000-20000
```

Escaneia o host local em busca de portas abertas ímpares no intervalo 1-10000, portas abertas no intervalo 30000-40000 e a porta 55555.

```sh
x ip tps 127.0.0.1 1-10000:2 30000-40000 55555
```

## Uso

```sh
x ip tps|tcp-portscan [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `-a` | Escaneia todas as portas (1-65535) |
| `-c` | concorrência máxima, padrão é 10000; esta é apenas a concorrência máxima, a concorrência real aumentará conforme as condições de rede |
| `-t`, `--timeout` | tempo limite, padrão é 0.5s para endereços de rede não internos e 0.1s para endereços de rede internos |
| `-r`, `--retry` | tentativas, padrão é 0 vezes |
