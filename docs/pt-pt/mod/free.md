---
url: /pt-pt/mod/free.md
---
# x free

Mostrar visão geral da memória + os 10 maiores consumidores de memória (agrupamento inteligente por predefinição). O Linux usa PSS para evitar contagem dupla da memória partilhada; o macOS usa footprint para uma medição precisa da memória


::: tip 【Modelo de memória do Linux】
Equação básica:

  total = used + free + buff/cache



Significado das colunas:

  total     : Memória física total

  used      : Memória usada (= total - free - buff/cache)

  free      : Memória totalmente livre

  shared    : Memória partilhada tmpfs/shm (subconjunto de buff/cache, normalmente não recuperável)

  buff/cache: Páginas de cache de ficheiros (recuperáveis, mas a parte partilhada normalmente não é)

  available : Memória disponível estimada (≈ free + cache recuperável, calculada pelo kernel)
:::

::: tip 【Modelo de memória do macOS】
Campos da camada Detail:

  hardware   : Reservado ao hardware (= hw.memsize - hw.memsize_usable)

  wired      : Reservado ao kernel (= Pages wired down), não pode ser paginada nem comprimida

  compressed : Dados comprimidos (= Pages occupied by compressor)

  app        : Conjunto de trabalho das aplicações (= Anonymous - purgeable)

  purgeable  : Cache recuperável (= Pages purgeable)

  cache      : Cache de ficheiros (= File-backed pages)

  available  : Memória livre (= Pages free + throttled, sem speculative)



Identidade fundamental (camada Detail = camada vm_stat):

  app + purgeable + cache ≈ active + inactive + spec
:::

::: tip
【Ferramentas relacionadas】Análise no nível de processo: x btop, x btm, x ps; Dados brutos: m mem, vm_stat
:::


## Exemplos

Mostrar a utilização da memória (legível por humanos)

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

Modo preciso, desduplicação de memória entre processos para grupos multiprocesso (macOS, mais lento, mas exato)

```sh
x free --precise
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x free run](/pt-pt/mod/free/run.md) | Mostrar a utilização da memória |
| [x free top](/pt-pt/mod/free/top.md) | Mostrar os processos que mais consomem memória (equivalente a --top) |
