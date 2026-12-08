---
url: /pl/mod/dbnomics/cookbook-7.md
---

# Codex — opowiadaj historie z danych z 43 tys. zbiorów

„Pomóż mi opowiedzieć historię z danych o globalnej zmianie klimatu" — daj Codex temat, a on przeszuka 43 000 zbiorów danych, wybierze najbardziej przekonujące dane, zbuduje narrację i wygeneruje bogato ilustrowany raport z wizualizacjami.

Dawniej taka praca zajmowała analitykowi danych kilka dni. Teraz wystarczy powiedzieć Codex, czego potrzebujesz, a `x dbnomics` zajmie się tym.

## Szybki start

```bash
Użyj x dbnomics, aby opowiedzieć historię z danych o chińskim cudzie gospodarczym z ostatnich 40 lat — muszę zrozumieć kluczowe czynniki wzrostu gospodarki Chin
```

Codex samodzielnie przeszukuje wielowymiarowe dane, w tym PKB, dochód na głowę mieszkańca, wolumen handlu i postęp industrializacji, i wybiera najbardziej przekonujące wskaźniki, aby zbudować narrację. Raport zawiera: krzywą wzrostu PKB Chin, zmiany dochodu na głowę mieszkańca, ekspansję skali handlu, postęp industrializacji kluczowych branż oraz analityczną interpretację tekstową.

## FAQ

### P: Jak używać polecenia search?

`x dbnomics search` wykonuje przeszukiwanie pełnego tekstu w 43 000 zbiorach danych:

```bash
x dbnomics search "climate change"
x dbnomics search "population aging"
x dbnomics search "income inequality"
```

Codex filtruje z wyników najbardziej reprezentatywne szeregi danych.

### P: Jak Codex buduje narrację?

Zwykle według następującej struktury:
1. **Wprowadzenie tła** — ustala kontekst danymi makro, na przykład „PKB Chin w 1980 roku wynosiło zaledwie 191,1 mld USD"
2. **Prezentacja trendów** — ukazuje zmiany na podstawie szeregów czasowych, takich jak krzywe wzrostu PKB i ekspansja wolumenu handlu
3. **Analiza porównawcza** — porównuje z innymi krajami w tym samym okresie, na przykład „wzrost PKB Chin znacznie przekroczył średnią światową"
4. **Głębsze wnioski** — analizuje kluczowe czynniki wzrostu, takie jak industrializacja i urbanizacja nastawiona na eksport

### P: Czy mogę określić styl narracji?

Tak. Powiedz Codex, jakiego stylu chcesz:
- „Styl naukowy" — rzeczowy, oparty na danych
- „Styl popularnonaukowy" — język zrozumiały dla szerokiego czytelnika
- „Styl dziennikarski" — struktura zbliżona do artykułów reporterskich

### P: Czy mogę dodać własne perspektywy?

Tak. Po wygenerowaniu raportu powiedz Codex, co chcesz dodać, na przykład „uwzględnij perspektywę transformacji przemysłu w Chinach", a Codex dostosuje narrację do Twojej perspektywy.

### P: Czy raport można wyeksportować do PDF?

Tak. Użyj wbudowanej funkcji drukowania w przeglądarce, aby wyeksportować do PDF, albo poproś Codex o plik z danymi źródłowymi do użycia z innymi narzędziami.
