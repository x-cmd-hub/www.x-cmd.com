---
url: /pt-pt/mod/epoch.md
---
# x epoch

Obter, calcular e verificar timestamps Unix epoch; suporta segundos / milissegundos / diferença / intervalo / repositório de ficheiros


::: tip
Medir o tempo de um script: `start=$(x epoch ms)` no início, `x epoch minus "$start"` no fim; usa -H para o formato 1h30m
:::

::: tip
O token ou a cache está prestes a expirar? `x epoch now --le 5m <ts>` para timestamps em bruto; `x epoch store is --le 5m <key>` para ficheiros do repositório
:::

::: tip
Vários scripts partilham um ficheiro de cache/lock? Usa o repositório: predefinição $___X_CMD_ROOT_DATA/epoch/store/&lt;key&gt;; usa --store para mudar o diretório
:::

::: tip
Subcomandos com sufixo `_` (get_/ms_/real_/real3_/now_/minus_/read_) são variantes silenciosas: definem x_ em vez de imprimir, para tratamento posterior em scripts
:::


## Exemplos

Exemplo: timestamp atual em segundos

```sh
x epoch get
```

Exemplo: timestamp atual com decimais de milissegundo

```sh
x epoch real
```

Exemplo: segundos desde esse timestamp até agora

```sh
x epoch minus 1710000000
```

Exemplo: carimbar os artefactos de build com a época atual

```sh
x epoch store write build-artifacts
```

Cenário: validar se o token tem entre 10 min e 1 h (verificação de expiração iminente)

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Cenário: verificar se o timestamp na cache do utilizador é dos últimos 5 minutos

```sh
x epoch now --le 5m -f "$HOME/.local/cache/myapp.start.epoch"
```

Cenário: carimbar metadados do pacote + verificação de TTL de 7 dias (fluxo completo)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Cenário: timestamp na cache do utilizador + verificação de TTL de 1 dia

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x epoch get](/pt-pt/mod/epoch/get.md) | Obter o timestamp Unix atual (segundos inteiros) |
| [x epoch ms](/pt-pt/mod/epoch/ms.md) | Obter o timestamp Unix atual (milissegundos inteiros, ex. 1710000000123) |
| [x epoch real](/pt-pt/mod/epoch/real.md) | Obter o timestamp Unix atual (segundos com decimais de milissegundo, ex. 1710000000.123) |
| [x epoch day](/pt-pt/mod/epoch/day.md) | Número do dia inteiro atual (epoch/86400, estável no mesmo dia) |
| [x epoch river](/pt-pt/mod/epoch/river.md) | Algumas coordenadas no rio do tempo |
| [x epoch minus](/pt-pt/mod/epoch/minus.md) | Calcular a diferença entre timestamps, com saída legível opcional |
| [x epoch now](/pt-pt/mod/epoch/now.md) | Verificar se um timestamp está dentro de uma duração em relação a agora (requer --le e/ou --ge) |
| [x epoch store](/pt-pt/mod/epoch/store.md) | Operações de ficheiros epoch baseadas em repositório (write, read, is, rm); suporta substituições de caminho com --store/--fp |
