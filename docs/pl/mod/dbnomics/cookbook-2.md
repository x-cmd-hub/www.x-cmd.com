---
url: /pl/mod/dbnomics/cookbook-2.md
---

# x dbnomics: ściśnij poszukiwanie i czyszczenie danych do jednego polecenia

Chcesz sprawdzić, czy inflacja w USA rzeczywiście słabnie i czy rynek pracy traci dynamikę. Potrzebujesz czterech punktów danych: CPI, stopy bezrobocia, wolnych miejsc pracy i rentowności 10-letnich obligacji USA.

Cztery punkty danych, cztery różne strony, cztery różne formaty. Niektóre są miesięczne, niektóre roczne. Kończysz więc gimnastyką z VLOOKUP-ami w Excelu, żeby umieścić wszystko na jednej osi czasowej. Samo przygotowanie danych zajmuje ponad pół godziny.

x dbnomics rozwiązuje to jednym poleceniem `align` — pobiera wszystko naraz i automatycznie wyrównuje osie czasowe, uzupełniając brakujące wartości dla różnych częstotliwości. To, co zajmowało 40 minut mieszania w danych, trwa teraz 30 sekund.

## Szybki start

```bash
# Odpytaj pojedynczy wskaźnik
x dbnomics data bls.cpi --csv

# Wyrównaj wiele wskaźników
x dbnomics align --csv bls.cpi bls.unemployment fed.10y bis.eur

# Zapisz do pliku
x dbnomics align --csv bls.cpi bls.unemployment fed.10y > weekly-report.csv
```

---

## FAQ

### P: Czym różni się align od data?

`data` pobiera pojedynczy szereg. `align` pobiera naraz wiele szeregów i automatycznie wyrównuje osie czasowe — gdy źródła danych mają różną granulację czasową (miesięczną, kwartalną, roczną), serwer automatycznie je ujednolica i uzupełnia brakujące wartości. Do wszelkich analiz porównawczych używaj `align`.

### P: Co jeśli dane z różnych stron mają różne częstotliwości?

align obsługuje to automatycznie. Na przykład CPI z BLS jest miesięczne, a cena złota z WB roczna — po wyrównaniu wszystko zostaje ujednolicone do miesięcznego, a miesiące bez danych rocznych są uzupełniane wartością null.

### P: Jakie gotowe aliasy są dostępne?

Inflacja (`bls.cpi`, `imf.us.inflation`), wzrost (`imf.cn.gdp.growth`), zatrudnienie (`bls.unemployment`, `bls.payrolls`), stopy procentowe (`fed.10y`, `bis.rate.us`), kursy walut (`bis.eur`, `bis.cny`), surowce (`wb.gold`, `wb.oil`), finanse publiczne (`imf.us.gov.debt.gdp`). Pełną listę znajdziesz przez `x dbnomics alias`.

### P: Czy mogę uruchamiać to cyklicznie?

Tak. Wstaw polecenie `align` do crontaba, aby uruchamiało się okresowo, zapisywało wyniki pod stałą ścieżką i współpracowało ze skryptami Excela lub Pythona, automatycznie generując wykresy.

### P: Jak znaleźć potrzebne dane?

`x dbnomics search "GDP"` wyszukuje pełny tekst → `x dbnomics dataset ECB` pozwala przeglądać zbiory danych → `x dbnomics series ECB MIR` pozwala obejrzeć konkretny szereg → gdy znajdziesz przydatny identyfikator, dodaj go do swojego skryptu.
