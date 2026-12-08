---
url: /pl/mod/dbnomics/align.md
---
# x dbnomics align

Pobierz wiele szeregów wyrównanych do jednej osi czasu


::: tip
Bez flagi formatu terminale interaktywne otwierają csv app; przy potoku lub przekierowaniu wynik to TSV.
:::

::: tip
Wewnętrznie korzysta z API JSON (align_periods=1) dla rzeczywistego wyrównania, brakujące wartości są wypełniane przez null.
:::

::: tip
Wyrównuj łącznie szeregi tego samego dostawcy o tej samej częstotliwości, aby uniknąć nadmiaru wartości null.
:::

::: tip
Zobacz x dbnomics --help, aby poznać metody wyszukiwania aliasów i pełnych ID
:::


## Przykłady

Porównaj CPI USA/Niemiec/Japonii; terminal interaktywny otwiera csv app, przy potoku wynik to TSV

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

Format CSV: porównaj PKB USA/Chin, odpowiednie do importu do bazy danych, arkuszy lub skryptów

```sh
x dbnomics align --csv imf.us.gdp imf.cn.gdp
```

Format TSV: porównaj krzywą rentowności obligacji skarbowych USA, odpowiednie do potoków z awk/grep

```sh
x dbnomics align --tsv fed.10y fed.2y fed.3m
```

Format JSON: porównaj CPI USA/Chin/Niemiec, pełna odpowiedź API do użytku programistycznego

```sh
x dbnomics align --json imf.us.cpi imf.cn.cpi imf.de.cpi
```

Porównaj CPI i PPI w USA (BLS miesięcznie)

```sh
x dbnomics align bls.cpi bls.ppi
```

Porównaj wzrost PKB Chin/Niemiec/Japonii (IMF ročnie)

```sh
x dbnomics align imf.cn.gdp.growth imf.de.gdp.growth imf.jp.gdp.growth
```

Porównaj wzrost PKB Chin/Indii/Wietnamu (wschodząca Azja)

```sh
x dbnomics align imf.cn.gdp.growth imf.in.gdp.growth imf.vn.gdp.growth
```

Porównaj przychody i wydatki rządu USA (% PKB)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

Porównaj dług państwowy USA/Japonii/Niemiec (% PKB)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.jp.gov.debt.gdp imf.de.gov.debt.gdp
```

Porównaj PKB wg PPP USA/Chin/Indii

```sh
x dbnomics align imf.us.ppp imf.cn.ppp imf.in.ppp
```

Porównaj PKB na mieszkańca wg PPP USA/Singapuru/Korei

```sh
x dbnomics align imf.us.ppp.pc imf.sg.ppp.pc imf.kr.ppp.pc
```

Porównaj stopy procentowe Fed/ECB/BOJ

```sh
x dbnomics align bis.rate.us bis.rate.eu bis.rate.jp
```

Porównaj stopę bezrobocia USA/Niemiec/Francji

```sh
x dbnomics align imf.us.unemployment imf.de.unemployment imf.fr.unemployment
```

Porównaj stopy oszczędności narodowych USA/Japonii/Niemiec (% PKB)

```sh
x dbnomics align imf.us.savings imf.jp.savings imf.de.savings
```

Porównaj inflację rdzeniową USA i Niemiec

```sh
x dbnomics align imf.us.core.inflation imf.de.core.inflation
```

Porównaj rachunki bieżące USA/Niemiec/Japonii (% PKB)

```sh
x dbnomics align imf.us.ca imf.de.ca imf.jp.ca
```

Porównaj udział USA/Chin/Indii w światowym PKB (PPP)

```sh
x dbnomics align imf.us.ppp.share imf.cn.ppp.share imf.in.ppp.share
```

Porównaj dług publiczny brutto i netto USA (% PKB)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.net.debt.gdp
```

Porównaj dynamikę eksportu i importu towarów USA

```sh
x dbnomics align imf.us.goods.exports imf.us.goods.imports
```

Porównaj trendy kursów EUR/CNY/JPY

```sh
x dbnomics align bis.eur bis.cny bis.jpy
```

Porównaj trendy cen złota/ropy/miedzi

```sh
x dbnomics align wb.gold wb.oil wb.copper
```

Porównaj wzrost PKB UE/USA/ASEAN

```sh
x dbnomics align imf.eu.gdp.growth imf.us.gdp.growth imf.asean.gdp.growth
```

Porównaj inflację w gospodarkach rozwiniętych i rozwijających się

```sh
x dbnomics align imf.advanced.inflation imf.emerging.inflation
```

Porównaj bezrobocie w UE/USA/strefie euro

```sh
x dbnomics align imf.eu.unemployment imf.us.unemployment imf.euro.unemployment
```

Krzywa Phillipsa: inflacja w USA a bezrobocie

```sh
x dbnomics align imf.us.inflation imf.us.unemployment
```

Prawo Okuna: wzrost PKB USA a bezrobocie

```sh
x dbnomics align imf.us.gdp.growth imf.us.unemployment
```

Wzrost BRICS: wzrost PKB Chin/Brazylii/Indii/Rosji

```sh
x dbnomics align imf.cn.gdp.growth imf.br.gdp.growth imf.in.gdp.growth imf.ru.gdp.growth
```

Krzywa Beveridge'a: bezrobocie w USA a liczba wakatów

```sh
x dbnomics align bls.unemployment bls.jolts
```

Trwałość finansowa: dług, dochody i wydatki USA (% PKB)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

Dług publiczny: dług rządowy Włoch/Grecji/Hiszpanii/Niemiec (% PKB)

```sh
x dbnomics align imf.it.gov.debt.gdp imf.gr.gov.debt.gdp imf.es.gov.debt.gdp imf.de.gov.debt.gdp
```

Bilans oszczędności i inwestycji: oszczędności vs inwestycje USA (% PKB)

```sh
x dbnomics align imf.us.savings imf.us.investment
```

Dynamika handlu: wzrost eksportu i importu USA

```sh
x dbnomics align imf.us.exports imf.us.imports
```

Konkurencyjność eksportowa: wzrost eksportu Niemiec/Chin/Japonii

```sh
x dbnomics align imf.de.exports imf.cn.exports imf.jp.exports
```

Wzrost napędzany inwestycjami: wzrost PKB Korei a wskaźnik inwestycji

```sh
x dbnomics align imf.kr.gdp.growth imf.kr.investment
```

Premia za termin: spread 10-letnich i 30-letnich obligacji USA

```sh
x dbnomics align fed.10y fed.30y
```

Globalny obraz gospodarki: udział Chin/USA/UE/Japonii w światowym PKB (MFW PPP)

```sh
x dbnomics align imf.cn.ppp.share imf.us.ppp.share imf.eu.ppp.share imf.jp.ppp.share
```

Transatlantycki rynek pracy: bezrobocie w USA/Wielkiej Brytanii/Francji

```sh
x dbnomics align imf.us.unemployment imf.uk.unemployment imf.fr.unemployment
```

Globalne nierównowagi: saldo rachunku bieżącego USA/Chin/Niemiec/Japonii

```sh
x dbnomics align imf.us.ca imf.cn.ca imf.de.ca imf.jp.ca
```

Metale szlachetne: trendy cen złota i srebra

```sh
x dbnomics align wb.gold wb.silver
```

Cykl surowcowy: ceny ropy i miedzi (barometr cyklu koniunktury)

```sh
x dbnomics align wb.oil wb.copper
```

USA vs świat: PKB USA a wzrost globalny

```sh
x dbnomics align imf.us.gdp.growth imf.world.gdp.growth
```

Inflacja w krajach rozwijających się: Ameryka Łacińska/Bliski Wschód/Afryka

```sh
x dbnomics align imf.latam.inflation imf.mideast.inflation imf.africa.inflation
```

PKB podejściem wydatkowym: konsumpcja/inwestycje/eksport/import Niemiec w CSV do arkuszy (Eurostat rocznie)

```sh
x dbnomics align --csv "Eurostat/nama_10_gdp/A.CLV05_MEUR.P3.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P51G.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P6.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.B1G.DE"
```

PKB podejściem produkcyjnym: wartość dodana Niemiec według branż w CSV do arkuszy (rolnictwo/przemysł/budownictwo/usługi, Eurostat rocznie)

```sh
x dbnomics align --csv "Eurostat/nama_10_a10/A.CLV05_MEUR.A.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.B-E.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.F.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.G-I.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.J.B1G.DE"
```

PKB podejściem wydatkowym: PKB i konsumpcja USA w CSV do arkuszy (OECD rocznie, USD)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

PKB podejściem wydatkowym: PKB i konsumpcja Chin w CSV do arkuszy (OECD rocznie, CNY)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

PKB podejściem wydatkowym: konsumpcja/inwestycje/eksport/import Chin w % PKB w CSV (UNCTAD rocznie)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp consumption=unctad.cn.consumption investment=unctad.cn.investment exports=unctad.cn.exports imports=unctad.cn.imports
```

PKB podejściem wydatkowym: konsumpcja/inwestycje/eksport/import Japonii w % PKB w CSV (UNCTAD rocznie)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp consumption=unctad.jp.consumption investment=unctad.jp.investment exports=unctad.jp.exports imports=unctad.jp.imports
```

PKB podejściem wydatkowym: konsumpcja/inwestycje/eksport/import Europy w % PKB w CSV (UNCTAD rocznie)

```sh
x dbnomics align --csv gdp=unctad.eu.gdp consumption=unctad.eu.consumption investment=unctad.eu.investment exports=unctad.eu.exports imports=unctad.eu.imports
```

PKB podejściem wydatkowym: konsumpcja/inwestycje/eksport/import USA w % PKB w CSV (UNCTAD rocznie)

```sh
x dbnomics align --csv gdp=unctad.us.gdp consumption=unctad.us.consumption investment=unctad.us.investment exports=unctad.us.exports imports=unctad.us.imports
```

PKB podejściem produkcyjnym: górnictwo/usługi/rolnictwo/pozostałe Chin w % PKB w CSV (UNCTAD rocznie, suma=100%)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp mining=unctad.cn.mining services=unctad.cn.services agriculture=unctad.cn.agri other=unctad.cn.other total=unctad.cn.total-va
```

PKB podejściem produkcyjnym: przetwórstwo/usługi/rolnictwo/pozostałe Francji w % PKB w CSV (UNCTAD rocznie, suma=100%)

```sh
x dbnomics align --csv gdp=unctad.fr.gdp manufacturing=unctad.fr.manufacturing services=unctad.fr.services agriculture=unctad.fr.agri other=unctad.fr.other total=unctad.fr.total-va
```

PKB podejściem produkcyjnym: przetwórstwo/usługi/rolnictwo/pozostałe USA w % PKB w CSV (UNCTAD rocznie, suma=100%)

```sh
x dbnomics align --csv gdp=unctad.us.gdp manufacturing=unctad.us.manufacturing services=unctad.us.services agriculture=unctad.us.agri other=unctad.us.other total=unctad.us.total-va
```

PKB podejściem produkcyjnym: przetwórstwo/usługi/rolnictwo/pozostałe Japonii w % PKB w CSV (UNCTAD rocznie, suma=100%)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp manufacturing=unctad.jp.manufacturing services=unctad.jp.services agriculture=unctad.jp.agri other=unctad.jp.other total=unctad.jp.total-va
```

PKB podejściem produkcyjnym: przetwórstwo/usługi/rolnictwo/pozostałe Niemiec w % PKB w CSV (UNCTAD rocznie, suma=100%)

```sh
x dbnomics align --csv gdp=unctad.de.gdp manufacturing=unctad.de.manufacturing services=unctad.de.services agriculture=unctad.de.agri other=unctad.de.other total=unctad.de.total-va
```

## Użycie

```sh
x dbnomics align [FLAGS] <#1> <#2> <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator pierwszej serii lub alias |
| `#2` | Identyfikator drugiej serii lub alias |
| `#n` | Dodatkowe identyfikatory serii lub aliasy (zalecany ten sam dostawca i ta sama częstotliwość) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--csv` | Wyjście w formacie CSV (domyślnie) |
| `--tsv` | Wyjście w formacie TSV |
| `--json` | Wyjście w formacie JSON |
| `--raw` | Surowa odpowiedź JSON API |
| `--limit` | Liczba zwracanych obserwacji |
| `--offset` | Liczba pomijanych obserwacji |
