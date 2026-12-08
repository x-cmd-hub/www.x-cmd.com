---
url: /pl/mod/pixi/cookbook-1.md
---

# x pixi - z łatwością opanuj Pixi, wieloplatformowe narzędzie do zarządzania pakietami

Dla pasjonatów wiersza poleceń ceniących wydajność i spójność między platformami `pixi` to świetne narzędzie oparte na potężnym ekosystemie conda. Moduł `x pixi` idzie jeszcze dalej i chce zapewnić ci płynniejsze, inteligentniejsze doświadczenie z `pixi`. Nie tylko automatycznie obsługuje instalację i aktywację `pixi`, ale także optymalizuje sposób pobierania dla użytkowników w Chinach, wprowadzając wygodne polecenia takie jak `la` czy `use` i czyniąc zarządzanie pakietami oraz konfigurację środowiska prostszym niż kiedykolwiek.

<Terminal demo="/mod/pixi.en.json" size="large" />

## Pierwsze uruchomienie? `x pixi` zajmie się wszystkim!

Zapomnij o żmudnych krokach instalacji! Przy pierwszym uruchomieniu poleceń związanych z `x pixi` nastąpi automatyczne wykrycie twojego środowiska. Jeśli `pixi` nie jest jeszcze zainstalowane, `x pixi` pobierze je, zainstaluje i aktywuje za ciebie. Użytkownicy w Chinach kontynentalnych dodatkowo otrzymają inteligentny wybór szybszego źródła mirrorów z Codebergu — koniec z oczekiwaniem na pobieranie.

::: tip
Jeśli chcesz po prostu odkrywać świat `pixi`, uruchom `x pixi`, aby wystartować interfejs interaktywny
:::

Jeśli chcesz po prostu odkrywać świat `pixi`, wystarczy uruchomić:

```sh
x pixi
```

To uruchomi interfejs interaktywny (oparty na `fzf`), który pozwala ci:

1.  **Przeszukiwać rozmycie** ogromnej liczby pakietów obsługiwanych przez `pixi`.
2.  **Podglądać w czasie rzeczywistym** szczegóły pakietów.
3.  **Szybko wybierać** kolejne kroki, takie jak przeglądanie szczegółów, jednorazowe uruchomienie czy instalacja globalna.

**(Ilustracja: interfejs interaktywnej wyszukiwania i podglądu fzf uruchomiony przez `x pixi`)**

Ta interaktywna przeglądarka to doskonały punkt wejścia do odkrywania nowych narzędzi i poznawania szczegółów pakietów.

## Zarządzanie pakietami: `use` i `unuse`

`x pixi` wprowadza polecenia `use` i `unuse` w stylu x-cmd, dzięki którymi możesz bardziej intuicyjnie zarządzać pakietami oprogramowania zainstalowanymi globalnie przez `pixi` (te pakiety zwykle znajdują się w katalogu `~/.pixi/bin`).

**Instalowanie narzędzi:**

Chcesz zainstalować shell `fish` w swoim środowisku użytkownika? Wystarczy:

```sh
x pixi use fish
```

To jest równoznaczne z wykonaniem `pixi global install fish`. Możesz też zainstalować kilka pakietów naraz:

```sh
x pixi use fish jq  # Zainstaluj fish i jq jednocześnie
```

**Podgląd zainstalowanych narzędzi:**

Chcesz zobaczyć, które pakiety `pixi` masz zainstalowane globalnie?

```sh
x pixi use ls
```

To wypisze wszystkie globalnie zainstalowane pakiety wraz z ich zależnościami, równoważnie z `pixi global ls`.

**Odinstalowywanie narzędzi:**

Nie potrzebujesz już `fish`?

```sh
x pixi unuse fish
```

Albo użyj podpolecenia `use rm`:

```sh
x pixi use rm fish
```

Obie metody są równoważne z `pixi global uninstall fish` i usuwają pakiet ze środowiska globalnego.

## Sterowanie aktywacją środowiska: `--activate` i `--deactivate`

`x pixi` domyślnie wykonuje "aktywację" po instalacji, czyli dodaje katalog `bin` pakietu `pixi` (zwykle `~/.pixi/bin`) do zmiennej środowiskowej `PATH`, dzięki czemu możesz uruchamiać polecenia zainstalowane przez `pixi global install` z dowolnego miejsca.

::: warning
Jeśli chcesz, aby nowe okna terminala nie ładowały już automatycznie środowiska `pixi` (na przykład aby uniknąć potencjalnych konfliktów poleceń), możesz użyć poniższego polecenia
:::

Jeśli chcesz, aby nowe okna terminala nie ładowały już automatycznie środowiska `pixi` (na przykład aby uniknąć potencjalnych konfliktów poleceń), użyj:

```sh
x pixi --deactivate
```

Po wykonaniu nowo uruchomione shelle nie będą zawierały ścieżki `pixi`, a globalnie zainstalowane narzędzia `pixi` nie będą już bezpośrednio uruchamialne.

Chcesz to włączyć ponownie? Uruchom `x pixi --activate`.

`x pixi` łączy potężne możliwości `pixi` z filozofią wygody x-cmd, oferując bezproblemowe, wydajne i przyjazne użytkownikowi rozwiązanie do zarządzania pakietami. Niezależnie od tego, czy dopiero zaczynasz z `pixi`, czy chcesz zoptymalizować istniejący przepływ pracy, `x pixi` warto wypróbować.
