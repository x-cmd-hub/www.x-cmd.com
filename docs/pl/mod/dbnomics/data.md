---
url: /pl/mod/dbnomics/data.md
---
# x dbnomics data

Bezpośrednio pobierz obserwacje dla jednego szeregu


::: tip
Obsługiwana jest tylko jedna seria. Do wielu serii użyj align.
:::

::: tip
Bez flagi formatu otwierają terminale interaktywne aplikację csv; potok lub przekierowanie daje TSV.
:::

::: tip
Aliasy: identyfikatory bez / są najpierw dopasowywane do wzorców dynamicznych, potem do tabeli aliasów. Zobacz x dbnomics --help
:::


## Przykłady

Pobierz tempo wzrostu PKB Chin; w terminalu interaktywnym otwiera się aplikacja csv, przy potoku wyjście to TSV

```sh
x dbnomics data imf.cn.gdp.growth
```

Format CSV: PKB USA, odpowiedni do importu do bazy danych, arkuszy lub skryptów

```sh
x dbnomics data --csv imf.us.gdp
```

Format TSV: tempo wzrostu PKB Tajlandii, odpowiedni do potokowego przetwarzania z awk/grep

```sh
x dbnomics data --tsv imf.th.gdp.growth
```

Format JSON: PKB na mieszkańca Indii, pełna odpowiedź API do użycia programistycznego

```sh
x dbnomics data --json imf.in.gdp.pc
```

[IMF] Stopa bezrobocia w Korei

```sh
x dbnomics data imf.kr.unemployment
```

[IMF] Stopa inflacji w Japonii

```sh
x dbnomics data imf.jp.inflation
```

[IMF] Inflacja bazowa w USA (z wyłączeniem żywności i energii)

```sh
x dbnomics data imf.us.core.inflation
```

[IMF] Luka produkcyjna w USA

```sh
x dbnomics data imf.us.output.gap
```

[IMF] Dług publiczny USA (% PKB)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

[IMF] Dochody państwa Japonii (% PKB)

```sh
x dbnomics data imf.jp.gov.revenue.gdp
```

[IMF] Wydatki państwa Niemcy (% PKB)

```sh
x dbnomics data imf.de.gov.expenditure.gdp
```

[IMF] Zadłużenie netto rządu USA (% PKB)

```sh
x dbnomics data imf.us.gov.net.lending.gdp
```

[IMF] Zatrudnienie w USA (mln)

```sh
x dbnomics data imf.us.employment
```

[IMF] Ludność Chin (miliony)

```sh
x dbnomics data imf.cn.population
```

[IMF] Stopa oszczędności narodowych Japonii (% PKB)

```sh
x dbnomics data imf.jp.savings
```

[IMF] Stopa inwestycji Korei (% PKB)

```sh
x dbnomics data imf.kr.investment
```

[IMF] Rachunek bieżący Niemiec (% PKB)

```sh
x dbnomics data imf.de.ca
```

[IMF] Wzrost eksportu USA

```sh
x dbnomics data imf.us.exports
```

[IMF] Wzrost importu Chin

```sh
x dbnomics data imf.cn.imports
```

[IMF] Wzrost eksportu towarów z USA

```sh
x dbnomics data imf.us.goods.exports
```

[IMF] Deflator PKB USA

```sh
x dbnomics data imf.us.gdp.deflator
```

[IMF] Udział Chin w światowym PKB (PPP)

```sh
x dbnomics data imf.cn.ppp.share
```

[IMF] Realny PKB na mieszkańca USA wg PPP (międzyn. $ z 2017)

```sh
x dbnomics data imf.us.ppp.pc.real
```

[IMF] Dług netto państwa USA (% PKB)

```sh
x dbnomics data imf.us.gov.net.debt.gdp
```

[IMF] Saldo budżetowe USA (% PKB)

```sh
x dbnomics data imf.us.gov.balance.gdp
```

[IMF] Poziom indeksu rdzeniowego CPI USA

```sh
x dbnomics data imf.us.cpi.core
```

[BIS FX] Kurs EUR/USD

```sh
x dbnomics data bis.eur
```

[BIS FX] Kurs CNY/USD

```sh
x dbnomics data bis.cny
```

[BIS Rate] Stopa procentowa Fed

```sh
x dbnomics data bis.rate.us
```

[BIS Rate] Stopa procentowa ECB

```sh
x dbnomics data bis.rate.eu
```

[BIS Rate] Stopa procentowa Bank of Japan

```sh
x dbnomics data bis.rate.jp
```

[BLS] Miesięczne CPI USA

```sh
x dbnomics data bls.cpi
```

[BLS] Miesięczna stopa bezrobocia w USA

```sh
x dbnomics data bls.unemployment
```

[BLS] Miesięczne zatrudnienie poza rolnictwem w USA

```sh
x dbnomics data bls.payrolls
```

[FED] Rentowność 10-letnich obligacji skarbowych USA

```sh
x dbnomics data fed.10y
```

[FED] Rentowność 2-letnich obligacji skarbowych USA

```sh
x dbnomics data fed.2y
```

[WB] Roczna cena złota

```sh
x dbnomics data wb.gold
```

[WB] Roczna cena ropy naftowej

```sh
x dbnomics data wb.oil
```

[WB] Roczna cena miedzi

```sh
x dbnomics data wb.copper
```

[Pełny ID] PKB Korei

```sh
x dbnomics data IMF/WEO:2024-10/KOR.NGDPD.us_dollars
```

## Użycie

```sh
x dbnomics data [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | ID szeregu lub alias (tylko jedna seria) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--csv` | Wyjście w formacie CSV |
| `--tsv` | Wyjście w formacie TSV |
| `--json` | Wyjście w formacie JSON |
| `--raw` | Surowa odpowiedź JSON z API |
| `--limit` | Liczba obserwacji do zwrócenia |
| `--offset` | Liczba obserwacji do pominięcia |
