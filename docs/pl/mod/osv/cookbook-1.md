---
url: /pl/mod/osv/cookbook-1.md
---

# x osv - narzędzie do skanowania i wyszukiwania podatności open source

Moduł `x osv` to narzędzie wiersza poleceń do interakcji z projektem OSV (Open Source Vulnerabilities). Projekt OSV ma na celu dostarczenie ujednoliconej i łatwo dostępnej bazy podatności oprogramowania open source; jego oficjalna strona to [https://osv.dev](https://osv.dev). `x osv` pomaga deweloperom i użytkownikom łatwo uzyskiwać informacje o podatnościach open source i integruje narzędzia do skanowania, aby lepiej radzić sobie z problemami bezpieczeństwa oprogramowania.

::: tip
OSV to otwarta baza podatności obsługująca wiele ekosystemów, w tym PyPI, npm, Go i inne.
:::

## Wyszukiwanie informacji o podatnościach

Polecenie `x osv q` służy do wyszukiwania podatności dla wskazanego pakietu i wersji. Możesz podać nazwę pakietu (`-p` lub `--pkg`), numer wersji (`-v` lub `--version`) albo hash commita (`-c` lub `--commit`), aby wykonać zapytanie.

```bash
# Zapytaj o podatności wersji jq 1.7.1
x osv q -p jq -v 1.7.1

# Zapytaj o podatności OSS-Fuzz i jq
x osv q -p OSS-Fuzz,jq

# Zapytaj o podatności konkretnego commita
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Pobieranie szczegółów podatności

Polecenie `x osv vuln` służy do pobierania szczegółowych informacji o wskazanym identyfikatorze podatności. Możesz podać identyfikator podatności (np. `OSV-2020-111`, bez względu na wielkość liter), a opcjonalnie użyć parametrów `--json` lub `--yml`, aby określić format wyjścia.

```bash
# Pobierz informacje o podatności OSV-2020-111
x osv vuln OSV-2020-111

# Pobierz informacje o podatności OSV-2020-111 i wypisz w formacie JSON
x osv vuln --json OSV-2020-111
```

## Wypisywanie obsługiwanych ekosystemów

Polecenie `x osv eco` wypisuje wszystkie ekosystemy obsługiwane przez OSV.

```bash
x osv eco
```

## Skanowanie pod kątem podatności za pomocą osv-scanner

Polecenie `x osv scanner` używa narzędzia `osv-scanner` do skanowania różnych nośników (takich jak katalogi projektów, pliki) pod kątem zależności i dopasowywania wyników do bazy OSV.

```bash
# Skanuj zależności w katalogu projektu
x osv scanner project/dir/

# Skanuj wybrane pliki (np. requirements.txt, package-lock.json)
x osv scanner --lockfile requirements.txt
```

::: info
Polecenie `osv scanner fix` (funkcja eksperymentalna) skanuje manifesty i/lub pliki blokady pod kątem podatności i sugeruje poprawki
:::

## Generowanie raportów SARIF

Polecenie `x osv sarif` używa `osv-scanner` do skanowania pakietów zainstalowanych w systemie lub zależności lokalnego projektu i generowania ujednoliconych raportów SARIF (Static Analysis Results Interchange Format). Możesz wybrać menedżera pakietów (np. `dpkg`, `apk`, `pip`, `npm`, `docker`) oraz określić format wyjścia (np. `--json`, `--yml`, `--csv`).

```bash
# Skanuj pakiety dpkg i wygeneruj raport SARIF
x osv sarif dpkg

# Skanuj zależności npm w wskazanym katalogu i wygeneruj raport SARIF w formacie JSON
x osv sarif npm project/dir/ --json

# Skanuj zależności pip w wskazanym katalogu i wygeneruj raport SARIF
x osv sarif pip project/dir/
```

::: tip
Polecenie `x osv sarif auto` (funkcja eksperymentalna) automatycznie skanuje podatności systemowe i projektowe (obecnie obsługuje tylko automatyczne skanowanie projektów pip i npm)
:::

## Wyszukiwanie na stronie osv.dev

Polecenie `x osv :` (z prefiksem `:`) wyszukuje wskazaną treść na stronie osv.dev. Polecenie `x osv ::` (z prefiksem `::`) wyszukuje wskazaną treść na stronie osv.dev i używa AI do jej podsumowania.

```bash
# Szukaj podatności związanych z "git" na stronie osv.dev
x osv : git

# Szukaj "git" na stronie osv.dev i podsumuj wyniki za pomocą AI
x osv :: git
```

## Podsumowanie

`x osv` udostępnia kompletny zestaw narzędzi do wyszukiwania, skanowania i analizowania podatności oprogramowania open source. Łącząc różne polecenia i parametry, możesz sprawnie zarządzać problemami bezpieczeństwa w swoich projektach i je rozwiązywać. Odwiedź [https://x-cmd.com](https://x-cmd.com), aby dowiedzieć się więcej.
