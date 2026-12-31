---
url: /pt-br/mod/free.md
---
# x free

Mostrar visão geral da memória + os 10 maiores consumidores de memória (agrupamento inteligente por padrão). O Linux usa PSS para evitar contagem dupla da memória compartilhada; o macOS usa footprint para uso preciso da memória


::: tip 【Modelo de memória do Linux】
Equação básica:

  total = used + free + buff/cache



Significado das colunas:

  total     : Memória física total

  used      : Memória usada (= total - free - buff/cache)

  free      : Memória totalmente livre

  shared    : Memória compartilhada tmpfs/shm (subconjunto de buff/cache, normalmente não recuperável)

  buff/cache: Páginas de cache de arquivos (recuperáveis, mas a parte compartilhada normalmente não é)

  available : Memória disponível estimada (≈ free + cache recuperável, calculada pelo kernel)
:::

::: tip 【Modelo de memória do macOS】
Campos da camada Detail:

  hardware   : Reservado ao hardware (= hw.memsize - hw.memsize_usable)

  wired      : Reservado ao kernel (= Pages wired down), não pode ser trocada nem compactada

  compressed : Dados compactados (= Pages occupied by compressor)

  app        : Conjunto de trabalho dos aplicativos (= Anonymous - purgeable)

  purgeable  : Cache recuperável (= Pages purgeable)

  cache      : Cache de arquivos (= File-backed pages)

  available  : Memória livre (= Pages free + throttled, sem speculative)



Identidade fundamental (camada Detail = camada vm_stat):

  app + purgeable + cache ≈ active + inactive + spec
:::

::: tip
【Ferramentas relacionadas】Análise no nível de processo: x btop, x btm, x ps; Dados brutos: m mem, vm_stat
:::


## Exemplo

Mostrar o uso da memória (legível por humanos)

```sh
x free
```

Saída em formato CSV (linha única, para processamento)

```sh
x free --csv
```

Saída em formato TSV sem cabeçalho

```sh
x free --tsv --no-header
```

Atualizar a cada 2 segundos

```sh
x free -s 2
```

Atualizar a cada segundo, 10 vezes

```sh
x free -s 1 -c 10
```

Mostrar visão geral da memória + os 5 processos que mais usam memória

```sh
x free --top 5
```

Sem agrupamento, mostrar cada processo individualmente

```sh
x free --group none
```

Agrupar por nome do processo

```sh
x free --group cmd
```

Mostrar todos os processos (sem limite)

```sh
x free --top all
```

Mostrar apenas os processos cujo nome corresponde a chrome

```sh
x free --filter chrome
```

Corresponder a várias palavras-chave, mostrar tudo

```sh
x free --filter "chrome|node" --top all
```

Modo preciso, desduplicação de memória entre processos para grupos multiprocesso (macOS, mais lento, porém exato)

```sh
x free --precise
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x free run](/pt-br/mod/free/run.md) | Mostrar o uso da memória |
| [x free top](/pt-br/mod/free/top.md) | Mostrar os processos que mais consomem memória (equivalente a --top) |
