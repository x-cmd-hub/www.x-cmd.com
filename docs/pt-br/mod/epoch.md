---
url: /pt-br/mod/epoch.md
---
# x epoch

Obter, calcular e verificar carimbos de data/hora Unix epoch; suporta segundos / milissegundos / diferença / intervalo / repositório de arquivos


::: tip
Medir o tempo de um script: `start=$(x epoch ms)` no início, `x epoch minus "$start"` no fim; use -H para o formato 1h30m
:::

::: tip
O token ou o cache está prestes a expirar? `x epoch now --le 5m <ts>` para carimbos de data/hora brutos; `x epoch store is --le 5m <key>` para arquivos do repositório
:::

::: tip
Vários scripts compartilham um arquivo de cache/lock? Use o repositório: padrão $___X_CMD_ROOT_DATA/epoch/store/&lt;key&gt;; use --store para mudar o diretório
:::

::: tip
Subcomandos com sufixo `_` (get_/ms_/real_/real3_/now_/minus_/read_) são variantes silenciosas: definem x_ em vez de imprimir, para tratamento posterior em scripts
:::


## Exemplo

Exemplo: carimbo de data/hora atual em segundos

```sh
x epoch get
```

Exemplo: carimbo de data/hora atual com decimais de milissegundo

```sh
x epoch real
```

Exemplo: segundos desse carimbo de data/hora até agora

```sh
x epoch minus 1710000000
```

Exemplo: carimbar os artefatos de build com a época atual

```sh
x epoch store write build-artifacts
```

Cenário: validar se o token tem entre 10 min e 1 h (checagem de expiração iminente)

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Cenário: verificar se o carimbo de data/hora no cache do usuário é dos últimos 5 minutos

```sh
x epoch now --le 5m -f "$HOME/.local/cache/myapp.start.epoch"
```

Cenário: carimbar metadados do pacote + verificação de TTL de 7 dias (fluxo completo)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Cenário: carimbo de data/hora no cache do usuário + verificação de TTL de 1 dia

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x epoch get](/pt-br/mod/epoch/get.md) | Obter o carimbo de data/hora Unix atual (segundos inteiros) |
| [x epoch ms](/pt-br/mod/epoch/ms.md) | Obter o carimbo de data/hora Unix atual (milissegundos inteiros, ex. 1710000000123) |
| [x epoch real](/pt-br/mod/epoch/real.md) | Obter o carimbo de data/hora Unix atual (segundos com decimais de milissegundo, ex. 1710000000.123) |
| [x epoch day](/pt-br/mod/epoch/day.md) | Número do dia inteiro atual (epoch/86400, estável no mesmo dia) |
| [x epoch river](/pt-br/mod/epoch/river.md) | Algumas coordenadas no rio do tempo |
| [x epoch minus](/pt-br/mod/epoch/minus.md) | Calcular a diferença entre carimbos de data/hora, com saída legível opcional |
| [x epoch now](/pt-br/mod/epoch/now.md) | Verificar se um carimbo de data/hora está dentro de uma duração em relação a agora (requer --le e/ou --ge) |
| [x epoch store](/pt-br/mod/epoch/store.md) | Operações de arquivos epoch baseadas em repositório (write, read, is, rm); suporta substituições de caminho com --store/--fp |
