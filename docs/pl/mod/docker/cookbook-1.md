---
url: /pl/mod/docker/cookbook-1.md
---

# Przewodnik po x docker: interakcja w terminalu + GUI, kompleksowe zarządzanie kontenerami

We współczesnych przepływach pracy deweloperskiej i administracyjnej Docker jest jednym z podstawowych elementów infrastruktury. Aby podnieść codzienną wydajność i czytelność operacji, polecenie `x docker` opakowuje natywne polecenia Dockera, dając bardziej spójne, interaktywne i dopasowane do różnych scenariuszy doświadczenie użytkownika.

Ten przewodnik szczegółowo opisuje cztery podstawowe polecenia w `x docker`:

* `x docker ps`: wypisanie aktualnie działających kontenerów
* `x docker images`: podgląd pobranych obrazów
* `x docker fz`: filtrowanie i obsługa kontenerów lub obrazów przez interaktywny interfejs
* `x docker lz`: monitorowanie stanu kontenerów i wyjścia logów w uporządkowanym widoku

W połączeniu z opisanymi scenariuszami, funkcjami interaktywnymi i filozofią projektu pomoże Ci to zyskać na wydajności i obniżyć koszty w codziennym zarządzaniu kontenerami Dockera — niezależnie od tego, czy jesteś deweloperem, testerem, czy osobą odpowiedzialną za infrastrukturę.

Aby ograniczyć powtarzalne wpisywanie i podnieść wydajność operacji, `x docker` udostępnia domyślny alias `xd` oraz obsługę uzupełniania poleceń. Naciśnij Tab w interaktywnym terminalu, aby szybko uzupełnić podpolecenia i parametry, co zmniejsza obciążenie pamięci. W dalszych przykładach będziemy korzystać ze skróconego aliasu `xd`, co ułatwi intuicyjne zrozumienie roli i współpracy poszczególnych poleceń.

## 1. Polecenia informacyjne: `xd ps` i `xd images`

To dwa najczęściej używane podstawowe polecenia wśród użytkowników Dockera. W `x docker` nie tylko zachowują pierwotną semantykę, ale też automatycznie dobierają sposób prezentacji do środowiska terminala: jeśli terminal obsługuje interaktywny interfejs (na przykład TTY), informacje o kontenerach lub obrazach są wyświetlane w formie TUI; jeśli działasz w skrypcie albo w środowisku zwykłego tekstu, automatycznie przechodzi na strukturyzowane wyjście CLI, kompatybilne z zadaniami automatyzacji.

### `xd ps`

![1](/pl/image/mod/docker.1_1.webp)

Funkcja: wypisanie kontenerów aktualnie działających w systemie.

Funkcje (tryb interaktywny):

* przewijanie w górę i w dół po liście kontenerów;
* wyświetlanie kluczowych informacji, takich jak nazwa kontenera, obraz, stan, porty;
* szybkie wyszukiwanie rozmyte i wejście w widok szczegółów kontenera;
* otwieranie menu operacji, aby wykonać exec, stop, inspect i inne operacje.

### `xd images`

![2](/pl/image/mod/docker.1_2.webp)

Funkcja: wypisanie wszystkich lokalnych obrazów Dockera na bieżącym hoście.

Funkcje (tryb interaktywny):

* identyfikator obrazu, repozytorium, tag i rozmiar na pierwszy rzut oka;
* szybkie wyszukiwanie oraz porównywanie rozmiarów i wersji obrazów;
* możliwość wejścia w widok szczegółów obrazu lub menu operacji, aby wykonać usunięcie, uruchomienie i inne operacje.

### Przykłady scenariuszy

* gdy musisz szybko znaleźć stan kontenera usługi;
* przed zbiorczym czyszczeniem nieużywanych obrazów, aby potwierdzić wybór;
* aby utrzymać spójne zachowanie wyjścia w CI/CD, zdalnym debugowaniu i innych środowiskach bez interfejsu.

Ten mechanizm automatycznego dostosowania odzwierciedla jedno z kluczowych założeń `x docker`: **automatyczne przełączanie między trybem interaktywnym a trybem zwykłego tekstu zależnie od środowiska, z równowagą między pracą ręczną a automatyzacją skryptów.**

## 2. Podstawowe polecenie interaktywne: `xd fz`

`xd fz` to najbardziej interaktywne i wydajne polecenie w zestawie narzędzi `x docker`. Oparte na interfejsie TUI zrealizowanym za pomocą `fzf`, integruje funkcje zarządzania obrazami i kontenerami, dając spójne możliwości przeglądania, wyszukiwania rozmytego, podglądu i operacji. To główne narzędzie do codziennej, częstej pracy.

### Przegląd funkcji

* 📦 obsługa przełączania między widokiem obrazów a widokiem kontenerów (skróty: `tab` lub `ctrl-s`);
* 🔍 podgląd na bieżąco wyjścia `docker inspect` dla wybranej pozycji (z obsługą zawijania, powiększania i ukrywania);
* ⌨️ bogaty zestaw skrótów, wyszukiwanie rozmyte i szybkie operacje;
* 📜 menu operacji zawiera: wejście do kontenera, podgląd logów, usunięcie obrazu, uruchomienie kontenera i inne.

### Referencja skrótów

| Skrót | Opis działania |
|----------|---------------------|
| `tab`/`ctrl-s` | przełączanie między widokiem kontenerów a widokiem obrazów |
| `enter` | otwarcie menu operacji |
| `ctrl-w` | przełączanie zawijania okna podglądu |
| `ctrl-r` | przełączanie rozmiaru okna podglądu / jego ukrywanie |
| `↑ / ↓` | zaznaczanie w górę i w dół |

### Użycie

```bash
x docker fz
```

![3](/pl/image/mod/docker.1_3.webp)

Domyślnie wchodzi w widok kontenerów, do widoku obrazów możesz przejść skrótem `ctrl-s`.

![4](/pl/image/mod/docker.1_4.webp)

### Zalecane scenariusze użycia

* gdy zarządzasz dużą liczbą kontenerów i obrazów i chcesz szybko odnaleźć zasób;
* gdy nie pamiętasz identyfikatora kontenera, ale pamiętasz nazwę lub port;
* gdy chcesz wykonać operacje start, stop, delete bezpośrednio w wierszu poleceń, bez wychodzenia z interfejsu;
* gdy potrzebujesz zobaczyć szczegóły kontenera lub metadane obrazu przed podjęciem decyzji o aktualizacji.

### Dlaczego warto?

W porównaniu z `xd ps` lub `xd images` `fz` daje bardziej kompletne doświadczenie interaktywne, pozwalające wykonać więcej codziennych operacji bez GUI — idealne dla użytkowników średniozaawansowanych i zaawansowanych.


## 3. Interfejs graficzny w terminalu: `xd lz`

`xd lz` wywołuje polecenie [lazydocker](https://github.com/jesseduffield/lazydocker). Lazydocker to pełne narzędzie graficzne w terminalu do zarządzania zasobami Dockera, takimi jak kontenery, obrazy, sieci i wolumeny.

Sposób uruchomienia:

```bash
xd lz
```

Jest tożsamym z bezpośrednim uruchomieniem:

```bash
lazydocker
```

![5](/pl/image/mod/docker.1_5.webp)

### Funkcje

* podział ekranu na kontenery, obrazy, sieci, logi i inne moduły;
* obsługa oglądania logów, monitorowania stanu i analizy zasobów;
* intuicyjna obsługa, odpowiednia dla początkujących i osób przyzwyczajonych do interfejsów graficznych.

### Scenariusze zastosowania

* obserwowanie logów działania kontenerów lub zużycia zasobów;
* diagnozowanie problemów z siecią kontenerów;
* scenariusze kompleksowego monitorowania zasobów w wielu modułach.

Różnica względem `xd fz` polega na tym, że `lz` kładzie większy nacisk na „ciągłą obserwację" i „perspektywę całego stosu", co sprawia, że dobrze pasuje do użytkowników potrzebujących bardziej kompleksowej informacji o stanie.


## 4. Podsumowanie: jak współgrają poszczególne polecenia?

`x docker` zapewnia pełne pokrycie możliwości — od wiersza poleceń, przez interfejs interaktywny, po interfejs graficzny. Wybieraj elastycznie zależnie od potrzeb i środowiska terminala:

| Polecenie | Główny cel | Zalecany scenariusz |
|---------|-------------|---------------------|
| `x docker ps` | podgląd stanu kontenerów | szybkie uzyskanie listy działających kontenerów, użycie w skryptach |
| `x docker images` | podgląd obrazów lokalnych | czyszczenie obrazów, porównywanie wersji, filtrowanie tekstowe |
| `x docker fz` | wydajne interaktywne zarządzanie zasobami | główne narzędzie codzienne, dla osób intensywnie pracujących z kontenerami |
| `x docker lz` | oglądanie i zarządzanie w GUI | obserwacja logów, diagnozowanie stanu, wizualne planowanie zasobów |

Praktyczne rekomendacje dotyczące przepływu pracy:

* Codzienne operacje interaktywne: używaj interaktywnego interfejsu dostarczanego przez `x docker fz`, aby szybko przeglądać i zarządzać zasobami kontenerów.
* Zapytania wsadowe i zadania czyszczenia w skryptach: używaj `x docker ps/images` do zautomatyzowanego przetwarzania.
* Scenariusje monitorowania stanu i analizy logów: używaj `x docker lz`, aby szybko zobaczyć stan działania i logi kontenerów, co podnosi wydajność diagnozowania.


Dzięki zestawowi narzędzi `x docker` podnosimy wydajność zarządzania zasobami kontenerów, ujednolicamy punkty wejścia operacji i poprawiamy wrażenia z pracy w terminalu. To jest również cel X-CMD: **zrób więcej mniejszą liczbą poleceń; utrzymuj spójne doświadczenie pracy w większej liczbie środowisk.**
