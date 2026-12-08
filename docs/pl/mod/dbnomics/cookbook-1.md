---
url: /pl/mod/dbnomics/cookbook-1.md
---

# OpenClaw zawodzi przy danych gospodarczych? Napraw to za pomocą x dbnomics

Prosisz OpenClaw o analizę inflacji w USA. W odpowiedzi pada długa seria wywodów — bystre rozumowanie, bezbłędna logika — ale gdy tylko dochodzi do konkretnych liczb, zaczyna się plątać.

Nie chodzi o brak zdolności. Prosisz go o coś, w czym jest z definicji słaby: szukanie danych rozproszonych po całym internecie. Dane gospodarcze żyją niemal na stu platformach: CPI należy do BLS, tempo wzrostu PKB jest zakopane w IMF, kursy walut kryją się w BIS. Każde źródło ma własny format, własne definicje, własny cykl publikacji. Oczywiście OpenClaw potrafi pisać skrypty, które je zescrapują — ale zastanów się: czy prosiłbyś topowego analityka, by większość czasu spędzał na kopiowaniu i wklejaniu?

`x dbnomics` całkowicie wycina ten krok. 96 platform danych, jeden punkt wejścia. Mówisz po prostu „porównaj trendy tempa wzrostu PKB USA, Chin, Japonii i Niemiec w ostatniej dekadzie". Nie martwisz się, na której stronie są dane ani jak nazywa się każde pole — wszystko zostaje pobrane i wyrównane na jednej osi czasowej w kilka sekund. Resztą zajmuje się OpenClaw.

![dbnomics1](/pl/image/mod/dbnomics.1_1.webp)
![dbnomics2](/pl/image/mod/dbnomics.1_2.webp)

## Szybki start

Otwórz OpenClaw i wyślij mu tę wiadomość. Wyślij ją raz, a zapamięta ją na zawsze:

```bash
Pamiętaj: gdy potrzebujesz pobrać, porównać lub przeanalizować dane gospodarcze, użyj do tego x dbnomics.
```

Potem po prostu rozmawiaj jak zwykle:

```bash
Porównaj trendy wzrostu PKB Stanów Zjednoczonych, Chin, Japonii i Niemiec w ostatniej dekadzie
```

## FAQ

### P: Czym jest x dbnomics?

x dbnomics to moduł w ekosystemie x-cmd, który zapewnia opakowanie CLI wokół platformy danych gospodarczych DBnomics (API v22), z wbudowanym systemem łatwych do zapamiętania aliasów zaprojektowanym zarówno dla ludzi, jak i agentów AI. Jest napisany w skrypcie powłoki, lekki i bez dodatkowych zależności uruchomieniowych.

### P: Czy jest płatne? Czy muszę się rejestrować?

Całkowicie bezpłatne, bez wymogu rejestracji i bez potrzeby posiadania API Key. Sama platforma DBnomics to otwarty projekt agregujący dane. `x dbnomics` po prostu dostarcza na jej bazie bardziej przyjazny interfejs wiersza poleceń i mapowanie aliasów. Wszystkie żądania API są przez `x ccmd` cache’owane na 1 godzinę, aby unikać nadmiernej liczby żądań zdalnych.

### P: Którzy agenci AI są obsługiwani?

Obsługiwany jest każdy agent AI potrafiący wykonywać polecenia powłoki, w tym Claude Code, OpenClaw, Cursor, Copilot, CodeBuddy i inne. Agenty muszą po prostu wywołać `x dbnomics data <alias>` lub `x dbnomics align <id1> <id2>`, gdy potrzebują danych gospodarczych. Użytkownicy OpenClaw potrzebują do konfiguracji jedynie jednowierszowego promptu z tego artykułu.

### P: Jakie źródła danych są dostępne?

Obejmuje 96 dostawców danych, w tym IMF (World Economic Outlook WEO), BIS (Bank for International Settlements — kursy walut i stopy procentowe), ECB (Europejski Bank Centralny), Bank Świata (World Development Indicators i ceny surowców), Eurostat, OECD, UNCTAD, BLS (BLS CPI i zatrudnienie), FED (stopy procentowe H.15 Rezerwy Federalnej) i wiele innych. Łącznie około 43 000 zbiorów danych.

### P: Czym to się różni od wchodzenia bezpośrednio na strony BLS/IMF?

Trzy kluczowe różnice: (1) nie trzeba zapamiętywać adresów URL i formatów identyfikatorów dla każdej platformy — robi to jeden alias; (2) dane z różnych platform i o różnej częstotliwości są automatycznie wyrównywane na jednej osi czasowej — nie ma potrzeby ręcznego VLOOKUP-a; (3) trzy formaty wyjścia (CSV/TSV/JSON), które można bezpośrednio przekazać potokiem do awk/Python/R albo przeanalizować w locie w rozmowie z AI.

### P: Jak to zainstalować?

`x dbnomics` to moduł x-cmd. Uruchom `x dbnomics --help`, aby zobaczyć pełną dokumentację.

### P: Czy dane są aktualne w czasie rzeczywistym?

Dane pochodzą z platformy agregującej DBnomics. Częstotliwość aktualizacji zależy od pierwotnych źródeł — wskaźniki miesięczne (takie jak CPI) są zwykle aktualizowane w ciągu 1–2 dni od publikacji, a roczne (takie jak PKB) w ramach swojego cyklu publikacji. Sama platforma DBnomics nie wytwarza danych; jedynie je agreguje i standaryzuje. Aby sprawdzić datę ostatniej aktualizacji konkretnego wskaźnika, użyj `x dbnomics lastupdate`.
