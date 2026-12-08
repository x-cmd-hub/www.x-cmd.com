---
url: /pl/mod/dbnomics/cookbook-4.md
---

# Codex — pobieranie danych IMF WEO do prac naukowych

Pisanie prac z ekonomii często wymaga danych IMF WEO do wykresów. Dawniej oznaczało to przeszukiwanie strony IMF w poszukiwaniu zbiorów danych, zakładanie konta, pobieranie CSV, a następnie rysowanie wykresów w Pythonie lub Excelu. Samo znalezienie właściwego zbioru mogło zająć godziny.

Teraz wystarczy powiedzieć Codex, czego potrzebujesz, a `x dbnomics` zajmie się tym bezpośrednio.

## Szybki start

```bash
Użyj x dbnomics, aby znaleźć dane o wzroście PKB USA z WEO IMF — potrzebuję wykresu szeregu czasowego do pracy semestralnej
```

Codex używa aliasu `imf.us.gdp`, aby bezpośrednio odnaleźć dane o wzroście PKB USA z IMF WEO, generuje naukowy wykres liniowy szeregu czasowego i wypisuje plik CSV do importu do Stata, R lub Pythona do dalszej analizy.

## FAQ

### P: Jak używać dynamicznych aliasów IMF WEO?

Format to `imf.<kod kraju>.<przyrostek wskaźnika>`:

- `imf.us.gdp` — PKB USA (USD)
- `imf.us.gdp.growth` — wzrost PKB USA (% zmiany)
- `imf.us.gdp.ppp` — PKB USA według PPP
- `imf.cn.gdp.growth` — wzrost PKB Chin

Wszystkie przyrostki wskaźników znajdziesz poleceniem: `x dbnomics code weoseries`

Popularne przyrostki wskaźników:
- `gdp` — PKB (USD)
- `gdp.growth` — wzrost PKB (%)
- `cpi` — CPI
- `inflation` — stopa inflacji
- `unemployment` — stopa bezrobocia

### P: Czy wygenerowany wykres spełnia wymagania naukowe?

Tak. Wykresy zawierają podpisy osi, legendy i cytaty źródeł danych. Powiedz Codex „do pracy seminaryjnej", a wygeneruje grafikę zgodnie ze standardami naukowymi. Jednostki danych IMF WEO: persons (miliony), us_dollars (miliardy), pcent_change (% zmiany).

### P: Które oprogramowanie statystyczne zaimportuje te dane?

Pliki CSV można bezpośrednio zaimportować do:
- Stata: `insheet using "data.csv"`
- R: `read.csv("data.csv")`
- Python: `pandas.read_csv("data.csv")`
- Excel: otwórz bezpośrednio

### P: Jak napisać cytowanie?

Sugerowany format cytowania: „Source: International Monetary Fund (IMF), World Economic Outlook (WEO) Database, accessed via DBnomics platform." Pliki danych wygenerowane przez Codex zawierają kompletne informacje o źródle.

### P: Co jeśli potrzebuję danych dla wielu krajów do analizy panelowej?

Powiedz Codex „potrzebuję danych o wzroście PKB dla Chin, Indii, Brazylii, Rosji iRPA z lat 2000–2023 do regresji panelowej", a Codex pobierze je i wypisze w formacie panelowym.
