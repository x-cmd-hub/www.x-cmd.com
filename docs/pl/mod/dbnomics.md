---
url: /pl/mod/dbnomics.md
---
# x dbnomics

DBnomics to jeden z największych na świecie agregatorów danych ekonomicznych, obejmujący bezpłatne dane z IMF, Banku Świata, EBC i innych.

Ten moduł to lekka nakładka CLI x-cmd dla DBnomics Web API (v22).


::: tip Nie wymaga uwierzytelniania. Wszystkie żądania API są buforowane przez x ccmd na 1 godzinę.
Dokumentacja: https://api.db.nomics.world/v22
:::

::: tip Zalecana ścieżka eksploracji:
1. x dbnomics alias — sprawdź zdefiniowane aliasy (us.cpi, bis.eur itd.)
2. x dbnomics search &lt;keyword&gt; — pełnotekstowe wyszukiwanie w zbiorach danych
3. x dbnomics provider — przeglądaj dostawców danych
4. x dbnomics dataset &lt;provider&gt; — przeglądaj konkretne zbiory danych
5. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — wypisz serie
:::

::: tip Jak znaleźć pełny identyfikator serii:
1. x dbnomics provider — znajdź provider_code (np. IMF, BIS)
2. x dbnomics dataset &lt;provider&gt; — znajdź dataset_code (np. WEO:2024-10)
3. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — znajdź series_code

Format pełnego ID: provider_code/dataset_code/series_code
:::

::: tip
Podpolecenie data obsługuje tylko jedną serię. Do wyrównania wielu serii użyj align.
:::

::: tip Uwagi o jednostkach IMF WEO: persons = miliony, us_dollars = miliardy, pcent_change = zmiana procentowa.
API DBnomics nie podaje informacji o rzędzie wielkości; odwołuj się do oficjalnej dokumentacji każdego źródła danych.
:::

::: tip Dynamiczny alias IMF WEO — imf.&lt;cc&gt;.&lt;suffix&gt;
Przykłady: imf.th.gdp (PKB Tajlandii), imf.kr.cpi (CPI Korei), imf.cn.gdp.growth (wzrost PKB Chin)

Kody krajów: x dbnomics code region2

Sufiksy wskaźników: x dbnomics code weoseries
:::

::: tip Dynamiczny alias dla grup gospodarczych IMF WEO — imf.&lt;group&gt;.&lt;suffix&gt;
Przykłady: imf.eu.gdp (PKB UE), imf.g7.gdp.growth (wzrost G7), imf.asean.ppp (PPP ASEAN)

Grupy: eu (UE), euro (strefa euro), g7, asean, world, advanced, emerging, latam, mideast, devasia, africa, deveur

Pełna lista: x dbnomics code weoagg
:::

::: tip Dynamiczny alias kursów wymiany BIS — bis.&lt;currency&gt; (miesięcznie do USD)
Przykłady: bis.eur (euro), bis.cny (CNY), bis.jpy (JPY)

Kody walut: x dbnomics code currency
:::

::: tip Dynamiczny alias stóp bank centralnych BIS — bis.rate.&lt;cc&gt; (miesięczna stopa polityczna)
Przykłady: bis.rate.us (Fed), bis.rate.eu (EBC), bis.rate.jp (BOJ)

Kody krajów: x dbnomics code cbpol
:::

::: tip Zdefiniowane aliasy (bls.cpi, fed.10y, wb.gold itd.) obsługuje x dbnomics alias.
Identyfikatory bez / są najpierw dopasowywane do wzorców dynamicznych, a następnie do tabeli zdefiniowanych aliasów.
:::

::: tip Wskaźniki gov.* rozróżniają wartości bezwzględne i udziały: gov.revenue jest w walucie krajowej, gov.revenue.gdp to % PKB.
ppp.share to udział kraju w światowym PKB (w oparciu o PPP).
:::


## Przykłady

Pobierz tempo wzrostu PKB Chin (IMF WEO roczne)

```sh
x dbnomics data imf.cn.gdp.growth
```

Pobierz PKB USA według parytetu siły nabywczej (PPP)

```sh
x dbnomics data imf.us.ppp
```

Pobierz dług publiczny USA (% PKB)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

Pobierz dochody publiczne USA (% PKB)

```sh
x dbnomics data imf.us.gov.revenue.gdp
```

Pobierz inflację bazową USA (bez żywności i energii)

```sh
x dbnomics data imf.us.core.inflation
```

Pobierz lukę produkcyjną USA (% potencjalnego PKB)

```sh
x dbnomics data imf.us.output.gap
```

Pobierz zatrudnienie w Japonii (miliony)

```sh
x dbnomics data imf.jp.employment
```

Pobierz oszczędności narodowe Korei Południowej (% PKB)

```sh
x dbnomics data imf.kr.savings
```

Pobierz saldo rachunku bieżącego Niemiec (% PKB)

```sh
x dbnomics data imf.de.ca
```

Pobierz udział Chin w światowym PKB (w oparciu o PPP)

```sh
x dbnomics data imf.cn.ppp.share
```

Pobierz deflator PKB USA

```sh
x dbnomics data imf.us.gdp.deflator
```

Pobierz dług netto Japonii (% PKB)

```sh
x dbnomics data imf.jp.gov.net.debt.gdp
```

Pobierz tempo wzrostu PKB UE

```sh
x dbnomics data imf.eu.gdp.growth
```

Pobierz stopę inflacji G7

```sh
x dbnomics data imf.g7.inflation
```

Pobierz CPI USA (BLS miesięcznie)

```sh
x dbnomics data bls.cpi
```

Pobierz kurs EUR/USD

```sh
x dbnomics data bis.eur
```

Pobierz stopę funduszy rezerwy Federalnej

```sh
x dbnomics data bis.rate.us
```

Pobierz cenę złota (Bank Światowy rocznie)

```sh
x dbnomics data wb.gold
```

Porównaj CPI USA/Niemiec/Japonii (IMF WEO rocznie)

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

Porównaj dochody, wydatki i zaciągnięcie netto USA (% PKB)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp imf.us.gov.net.lending.gdp
```

Porównaj krzywą dochodowości obligacji skarbowych USA

```sh
x dbnomics align fed.10y fed.2y fed.3m
```

Porównaj PKB według PPP Chin/USA/Japonii (parytet siły nabywczej)

```sh
x dbnomics align imf.cn.ppp imf.us.ppp imf.jp.ppp
```

Wypisz wszystkie zdefiniowane aliasy

```sh
x dbnomics alias
```

Wypisz wszystkie sufiksy wskaźników IMF WEO

```sh
x dbnomics code weoseries
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x dbnomics provider](/pl/mod/dbnomics/provider.md) | Odpytywać dostawców danych |
| [x dbnomics dataset](/pl/mod/dbnomics/dataset.md) | Odpytywać zbiory danych |
| [x dbnomics series](/pl/mod/dbnomics/series.md) | Odpytywać szeregi czasowe |
| [x dbnomics search](/pl/mod/dbnomics/search.md) | Przeszukiwanie zbiorów danych pełnym tekstem |
| [x dbnomics lastupdate](/pl/mod/dbnomics/lastupdate.md) | Wypisz ostatnio zaktualizowane zbiory danych i dostawców |
| [x dbnomics index](/pl/mod/dbnomics/index.md) | Generuj i przeszukuj lokalny indeks zbiorów danych |
| [x dbnomics alias](/pl/mod/dbnomics/alias.md) | Pokaż tabelę zdefiniowanych aliasów wskaźników |
| [x dbnomics data](/pl/mod/dbnomics/data.md) | Bezpośrednio pobierz obserwacje dla jednego szeregu |
| [x dbnomics align](/pl/mod/dbnomics/align.md) | Pobierz wiele szeregów wyrównanych do jednej osi czasu |
| [x dbnomics code](/pl/mod/dbnomics/code.md) | Pokaż tabele referencyjne kodów do tworzenia dynamicznych aliasów. Szczegóły: x dbnomics code --help |
