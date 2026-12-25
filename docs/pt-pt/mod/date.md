---
url: /pt-pt/mod/date.md
---
# x date

Obter a hora atual, converter formatos de hora, calcular diferenças de tempo


::: tip Por omissão, exibe a hora atual no formato ISO (equivalente a x date dump)
--&lt;fmt&gt; assume ISO quando omitido; &lt;timestamp&gt; usa a hora atual quando omitido

Aceita carimbos de tempo em segundos/milissegundos/decimal (1743038674 / 1743038674123 / 1743038674.123)
:::

::: tip
Os programadores podem usar timestamp_ por eficiência
:::


## Exemplos

Exemplo: apresentar a hora atual em ISO (comportamento predefinido do dump)

```sh
x date dump
```

Exemplo: formato de string, adequado para nomes de ficheiros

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

Exemplo: apresentar a diferença de tempo de forma legível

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x date dump](/pt-pt/mod/date/dump.md) | Formata a hora atual ou um carimbo de tempo; a predefinição é ISO quando --&lt;fmt&gt; é omitido |
| [x date timestamp](/pt-pt/mod/date/timestamp.md) | Obter o carimbo de tempo atual (segundos) ou converter uma string de tempo em carimbo de tempo (aceita vários formatos ISO) |
| [x date timestamp_](/pt-pt/mod/date/timestamp_.md) | Guardar o carimbo de tempo atual na variável x_, ou converter uma string de tempo em carimbo de tempo (forma sem saída) |
| [x date iso2ts](/pt-pt/mod/date/iso2ts.md) | Converter uma string de tempo em formato ISO num carimbo de tempo (segundos) |
| [x date vlid2ts](/pt-pt/mod/date/vlid2ts.md) | Converter uma string vlid (AAMMDD_hhmmss) num carimbo de tempo (segundos) |
| [x date parse](/pt-pt/mod/date/parse.md) | Analisar uma string de tempo formatada num carimbo de tempo epoch (fmt predefinido '%Y-%m-%dT%H:%M:%S%z', usa o fuso do sistema quando não há deslocamento) |
| [x date diff](/pt-pt/mod/date/diff.md) | Calcula os dias entre duas datas (com um único argumento calcula a distância até hoje) |
| [x date minus](/pt-pt/mod/date/minus.md) | Calcula a diferença entre dois horários (saída em segundos, duração legível ou dias); aceita segundos de época ou strings de data; com um único argumento calcula a distância até agora |
