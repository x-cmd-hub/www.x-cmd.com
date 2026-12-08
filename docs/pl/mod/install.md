---
url: /pl/mod/install.md
---
# x install

Instalator dla różnych platform — wyszukiwanie i instalowanie oprogramowania i umiejętności, z wyborem interaktywnym, automatycznym najlepszym dopasowaniem dla CI/CD lub wyjściem strukturalnym dla agentów AI


::: tip x i to skrót od x install — identyczne pod każdym względem.
x i bun to to samo co x install bun.
:::

::: tip Zalecana ścieżka eksploracji:
1. x install --ls — wypisz całe zarejestrowane oprogramowanie (obsługuje wyjście --tsv)
2. x install — bez argumentów otwiera interaktywny interfejs fzf do przeglądania całego oprogramowania i umiejętności
3. x install &lt;nazwa&gt; — wypisuje wszystkie metody instalacji danego oprogramowania, wybór interaktywny
4. x install &lt;prefiks&gt;/&lt;nazwa&gt; — pomija wybór dzięki prefiksowi (np. brew/jq, best/bun)
:::

::: tip Format prefiksu: menedżer_pakietów/oprogramowanie
brew/jq, apt/git, npm/express, pip/httpie, cargo/ripgrep

sys/bun — systemowy menedżer pakietów

best/jq — automatyczny wybór najlepszej metody

skill/anthropics/pptx — ogólna umiejętność

clawhub/skill-vetter — umiejętność platformy clawhub.ai
:::

::: tip Instalacja nieinteraktywna (CI, skrypty) za pomocą --best, --sys, --withtool:
x install --best bun — automatyczny wybór według priorytetu

x install --sys bun — użyj systemowego menedżera pakietów

x install --withtool brew bun — użyj wskazanego menedżera pakietów

x install --best --priority brew,apt bun — własny priorytet

Wszystkie trzy obsługują instalację wsadową oraz --printcmd (wypisz bez wykonania):

x install --best --printcmd bun vim
:::

::: tip Instalowanie umiejętności z prefiksem skill/ lub clawhub/:
x install skill/anthropics/pptx

x install clawhub/skill-vetter

Domyślnie umiejętności trafiają do środowiska globalnego. Do kontroli wersji lub izolacji projektu użyj x skill: https://x-cmd.com/mod/skill
:::

::: tip Przepływ pracy agenta AI (Claude Code, OpenClaw itd.):
1. x install --search &lt;słowo kluczowe&gt; — zbiorcze wyszukiwanie w apt, brew, npm, skills.sh, clawhub.ai
2. x install --printinfo &lt;oprogramowanie&gt; — pokaż szczegóły i wszystkie metody instalacji
3. x install --best --printcmd &lt;oprogramowanie&gt; — podejrzyj polecenie instalacji, a następnie je wykonaj

Wyjście obsługuje --json, --tsv, --csv.
:::

::: tip Rozpoznawanie środowiska przez agentów AI (Claude Code, OpenClaw itd.):
x install --env — pobierz informacje o platformie, architekturze i dystrybucji

x install --available-tool — wypisz wszystkich obsługiwanych menedżerów pakietów

x install --available-tool --installed — pokaż tylko zainstalowanych menedżerów pakietów

Oba obsługują wyjście --json, --tsv, --csv.
:::


## Przykłady

Otwórz interaktywny interfejs, aby wyszukiwać, przeglądać i instalować oprogramowanie i umiejętności

```sh
x install
```

Interaktywnie wybierz i zainstaluj bun i vim

```sh
x install bun vim
```

Instaluj umiejętności w formacie skill/* lub clawhub/*

```sh
x install skill/anthropics/pptx clawhub/skill-vetter
```

Automatycznie wybierz najlepszą metodę instalacji bun

```sh
x install --best bun
```

Zainstaluj bun, preferując brew, z xpkg jako alternatywą

```sh
x install --best --priority brew,xpkg bun
```

Zainstaluj vim i bun za pomocą brew

```sh
x install --withtool brew vim bun
```

Podejrzyj najlepsze polecenie instalacji bun bez wykonywania

```sh
x install --best --printcmd bun
```

Podejrzyj polecenie instalacji bun przez brew bez wykonywania

```sh
x install --withtool brew --printcmd bun
```

Wypisz szczegółowe informacje i wszystkie metody instalacji bun

```sh
x install --printinfo bun
```

Wyprowadź informacje o bun w formacie JSON dla agentów AI

```sh
x install --printinfo --json bun
```

Wyświetl najnowszą kartę projektu jq (popularność, ostatnia aktywność, scorecard)

```sh
x install --report jq
```

Pokaż razem metody instalacji i kartę projektu jq

```sh
x install --info jq
```

Szukaj oprogramowania i umiejętności w wielu źródłach

```sh
x install --search ppt
```

Wypisz informacje o bieżącym środowisku systemowym

```sh
x install --env
```

Wypisz całe oprogramowanie zarejestrowane w module install

```sh
x install --ls
```

Wypisz wszystkich menedżerów pakietów obsługiwanych w bieżącym środowisku

```sh
x install --available-tool
```

Zaktualizuj pliki zasobów x install

```sh
x install --update
```
## Wprowadzenie



install to moduł, który pomaga użytkownikom szybko instalować różne oprogramowanie. Pozwala szybko znaleźć polecenie instalacji odpowiednie dla bieżącego systemu i uruchomić je, aby zainstalować oprogramowanie.

Moduł ten ma na celu uprościć proces wyszukiwania poleceń instalacji oprogramowania, dzięki czemu nie musisz przeszukiwać skomplikowanych stron w poszukiwaniu poleceń instalacji, ani ciągle przechodzić między przeglądarką a środowiskiem deweloperskim — możesz w ten sposób skupić się bardziej na samej pracy.



## Główne funkcje


1. **Prosto i jasno**: podaje wprost polecenie instalacji i źródło oprogramowania, bez dodawania zbędnych informacji.
2. **Szybko**: polecenie instalacji jest pobierane z lokalnego pakietu zasobów instalacyjnych, a nie z sieci. Dzięki temu nie ogranicza Cię prędkość łącza.
3. **Kompleksowo**: dla wskazanego oprogramowania podaje możliwie dużo metod instalacji, aby pokryć różne scenariusze użycia. Jednocześnie pakiet zasobów instalacyjnych jest regularnie utrzymywany i aktualizowany.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x install --ls](/pl/mod/install/--ls.md) | Wypisz całe oprogramowanie obsługiwane przez moduł install |
| [x install --report](/pl/mod/install/--report.md) | Wyświetl najnowszą migawkę karty projektu (popularność, ostatnia aktywność, scorecard) dla oprogramowania |
| [x install --info](/pl/mod/install/--info.md) | Wypisz razem przepis instalacji i kartę projektu oprogramowania |
| [x install --fzf](/pl/mod/install/--fzf.md) | Włącz interaktywny interfejs fzf dla modułu install |
| [x install --printinfo](/pl/mod/install/--printinfo.md) | Wypisz szczegółowe informacje i wszystkie metody instalacji oprogramowania (bez wykonywania) |
| [x install --printcmd](/pl/mod/install/--printcmd.md) | Wypisz tylko polecenia instalacji oprogramowania (bez wykonywania) |
| [x install --available-tool](/pl/mod/install/--available-tool.md) | Sprawdź dostępnych menedżerów pakietów w bieżącym środowisku |
| [x install --run](/pl/mod/install/--run.md) | Uruchom polecenie instalacji, aby zainstalować oprogramowanie (domyślnie wybór interaktywny) |
| [x install --best](/pl/mod/install/--best.md) | Automatycznie wybierz najlepszą metodę instalacji według priorytetu |
| [x install --sys](/pl/mod/install/--sys.md) | Instaluj za pomocą systemowego menedżera pakietów (brew, apt, dnf, apk itd.) |
| [x install --withtool](/pl/mod/install/--withtool.md) | Instaluj za pomocą wskazanego menedżera pakietów |
| [x install --search](/pl/mod/install/--search.md) | [EKSPERYMENTALNE] Wyszukiwanie oprogramowania i umiejętności w wielu źródłach pakietów i platformach umiejętności |
| [x install --env](/pl/mod/install/--env.md) | Wypisz informacje o bieżącym środowisku systemowym |
| [x install --update](/pl/mod/install/--update.md) | Zaktualizuj informacje o indeksie |
