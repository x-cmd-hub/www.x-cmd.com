---
url: /pt-br/mod/date.md
---
# x date

Obter a hora atual, converter formatos de hora, calcular diferenças de tempo


::: tip Por omissão, exibe a hora atual no formato ISO (equivalente a x date dump)
--&lt;fmt&gt; assume ISO quando omitido; &lt;timestamp&gt; usa a hora atual quando omitido

Aceita carimbos de tempo em segundos/milissegundos/decimal (1743038674 / 1743038674123 / 1743038674.123)
:::

::: tip
Desenvolvedores podem usar timestamp_ por eficiência
:::


## Exemplo

Exemplo: exibir a hora atual em ISO (comportamento padrão do dump)

```sh
x date dump
```

Exemplo: formato de string, adequado para nomes de arquivos

```sh
x date dump --str
```

Exemplo: ID curto em UTC

```sh
x date dump --vlid
```

Exemplo: converter carimbo de tempo para ISO (aceita s/ms/decimal)

```sh
x date dump --iso 1743038674
```

Exemplo: saída com formato personalizado no estilo strftime

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

Exemplo: obter o carimbo de tempo atual (segundos)

```sh
x date timestamp
```

Exemplo: converter uma string de tempo ISO em carimbo de tempo

```sh
x date timestamp '2026-03-27 12:00:00'
```

Exemplo: converter uma string de data em carimbo de tempo

```sh
x date iso2ts '2026-03-27'
```

Exemplo: converter um ID curto vlid em carimbo de tempo

```sh
x date vlid2ts '260327_092434'
```

Exemplo: calcular os dias entre duas datas

```sh
x date diff '2026-01-01' '2026-03-27'
```

Exemplo: calcular a distância de uma data até hoje

```sh
x date diff '2026-03-27'
```

Exemplo: calcular a diferença entre duas épocas (segundos)

```sh
x date minus 1743038674 1743000000
```

Exemplo: exibir a diferença de tempo de forma legível

```sh
x date minus --human 1743038674 1743000000
```

Exemplo: calcular a diferença em dias

```sh
x date minus --day 1743038674 1743000000
```

Exemplo: subtrair duas strings de data

```sh
x date minus --human '2025-03-27' '2025-03-26'
```

Exemplo: analisar uma string de tempo ISO em carimbo de tempo

```sh
x date parse '2026-03-27T09:24:34+0800'
```

Exemplo: analisar uma string de tempo com um fmt personalizado

```sh
x date parse --fmt '%Y/%m/%d' '2026/03/27'
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x date dump](/pt-br/mod/date/dump.md) | Formata a hora atual ou um carimbo de tempo; o padrão é ISO quando --&lt;fmt&gt; é omitido |
| [x date timestamp](/pt-br/mod/date/timestamp.md) | Obter o carimbo de tempo atual (segundos) ou converter uma string de tempo em carimbo de tempo (aceita vários formatos ISO) |
| [x date timestamp_](/pt-br/mod/date/timestamp_.md) | Salvar o timestamp atual na variável x_, ou converter uma string de tempo em timestamp (forma sem saída) |
| [x date iso2ts](/pt-br/mod/date/iso2ts.md) | Converter uma string de tempo em formato ISO em um carimbo de tempo (segundos) |
| [x date vlid2ts](/pt-br/mod/date/vlid2ts.md) | Converter uma string vlid (AAMMDD_hhmmss) em um carimbo de tempo (segundos) |
| [x date parse](/pt-br/mod/date/parse.md) | Analisar uma string de tempo formatada em um carimbo de tempo epoch (fmt padrão '%Y-%m-%dT%H:%M:%S%z', usa o fuso do sistema quando não há deslocamento) |
| [x date diff](/pt-br/mod/date/diff.md) | Calcule os dias entre duas datas (com um único argumento calcula a distância até hoje) |
| [x date minus](/pt-br/mod/date/minus.md) | Calcule a diferença entre dois horários (saída em segundos, duração legível ou dias); aceita segundos de época ou strings de data; com um único argumento calcula a distância até agora |
