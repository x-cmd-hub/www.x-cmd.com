---
url: /pt-pt/mod/date/dump.md
---
# x date dump

Formata a hora atual ou um carimbo de tempo; a predefinição é ISO quando --&lt;fmt&gt; é omitido

## Exemplos

Exemplo: apresentar a hora atual em ISO (predefinição do dump)

```sh
x date dump
```

Exemplo: pedir explicitamente o formato ISO para a hora atual

```sh
x date dump --iso
```

Exemplo: formato ISO com fuso horário UTC zero

```sh
x date dump --iso0
```

Exemplo: formato de string, adequado para nomes de ficheiros

```sh
x date dump --str
```

Exemplo: formato de nome de variável

```sh
x date dump --varname
```

Exemplo: formato de nome de variável UTC (sem deslocamento de fuso horário)

```sh
x date dump --varname0
```

Exemplo: ID curto em UTC

```sh
x date dump --vlid
```

Exemplo: saída no formato RFC 3339

```sh
x date dump --rfc
```

Exemplo: formato de cabeçalho de e-mail (RFC 2822 / RFC 5322)

```sh
x date dump --email
```

Exemplo: saída com formato personalizado no estilo strftime

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

Exemplo: saída no formato de hora do Go

```sh
x date dump --go '2006-01-02 15:04:05 Z07:00'
```

Exemplo: converter carimbo de tempo para ISO (aceita s/ms/decimal)

```sh
x date dump --iso 1743038674
```

Exemplo: converter carimbo de tempo para formato de string

```sh
x date dump --str 1743038674
```

Exemplo: converter carimbo de tempo para o formato de nome de variável

```sh
x date dump --varname 1743038674
```

Exemplo: converter carimbo de tempo para ID curto em UTC

```sh
x date dump --vlid 1743038674
```

Exemplo: especificar o deslocamento de fuso horário na saída

```sh
x date dump --offset '+0000' --iso
```

Exemplo: somar 1 dia à hora atual e depois formatar

```sh
x date dump -v 1d --iso
```

Exemplo: inverso, apresentar os segundos de época em bruto

```sh
x date dump --second 1743038674
```

## Utilização

```sh
x date dump [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Carimbo de tempo opcional (segundos/milissegundos/decimal); usa a hora atual quando omitido |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--iso` | Formato ISO AAAA-MM-DDThh:mm:ss+tz |
| `--str` | Formato de string AAAA-MM-DD_hh:mm:ss+tz (adequado para nomes de ficheiros) |
| `--varname` | Formato de nome de variável AAAA_MM_DD_hh_mm_ss_tz |
| `--vlid` | ID curto em UTC AAMMDD_hhmmss (ID de comprimento variável) |
| `--rfc` | Formato RFC 3339 AAAA-MM-DD hh:mm:ss+tz (compatível com ISO 8601, separado por espaço) |
| `--email` | Formato de cabeçalho de e-mail (RFC 2822 / RFC 5322): 'Fri, 27 Mar 2026 09:24:34 +0800' |
| `--fmt` | String de formato strftime personalizado; aceita %Y %y %m %d %H %M %S %z %:z %_z %a %A %b %B %N %[1-9]N %% |
| `--go` | Formato de hora do Go (referência 2006-01-02 15:04:05 MST); traduzido automaticamente para --fmt |
| `--offset` | Deslocamento de fuso horário explícito (ex.: +0800 / -0500 / +0000); usa o fuso do sistema quando omitido |
| `--second` | Inverso: apresentar os segundos de época em bruto (outras flags --&lt;fmt&gt; produzem strings de data) |
| `-v` | Aplicar um delta de tempo (unidades humantime: 1d/2h/30m/1y1mo ou segundos em bruto) e depois formatar |
