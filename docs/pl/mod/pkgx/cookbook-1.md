---
url: /pl/mod/pkgx/cookbook-1.md
---

# x pkgx - pożegnaj się z żmudną instalacją, uruchamiaj narzędzia natychmiast

Masz dość konfigurowania środowisk deweloperskich i instalowania zależności? Obawiasz się konfliktów wersji między różnymi projektami? Moduł `x pkgx` daje ci zupełnie nowe doświadczenie! Zbudowany na potężnym `pkgx` ([pkgx.dev](https://pkgx.dev)), pozwala pobierać i uruchamiać tysiące narzędzi open source bez żadnego wcześniejszego instalowania ani konfigurowania. Wyobraź sobie uruchomienie dowolnego narzędzia jednym poleceniem — jak magia!

## Interaktywne odkrywanie: Twój przenośny zestaw narzędzi

Chcesz dowiedzieć się, jakie ciekawe narzędzia obsługuje `pkgx`? Wystarczy wpisać w terminalu:

```sh
x pkgx
```

::: tip
To uruchamia interfejs interaktywny (odpowiednik uruchomienia `x pkgx ls`) z listą wszystkich dostępnych pakietów
:::

Interfejs interaktywny wyświetla wszystkie dostępne pakiety. Możesz je swobodnie przeglądać i wyszukiwać, tak jak kupuje się narzędzia w sklepie z aplikacjami. Pożegnaj się z niekończącymi się wyszukiwaniami w sieci — `x pkgx` przybliża ci cały świat narzędzi open source!

![x pkgx](/pl/image/mod/pkgx.1_1.webp)

![x pkgx](/pl/image/mod/pkgx.1_2.webp)

## Natychmiastowe uruchamianie: bezpośredni dostęp do poleceń, bez czekania

Najfajniejszą rzeczą w `pkgx` jest "natychmiastowe uruchamianie". Załóżmy, że chcesz użyć środowiska uruchomieniowego JavaScript `bun` do wykonania fragmentu kodu, ale go nie masz zainstalowanego. Nic nie szkodzi! Dzięki `x pkgx` możesz zrobić tak:

```sh
x pkgx bun --eval 'console.log("hello world")'
```

::: info
x pkgx automatycznie przygotowuje środowisko uruchomieniowe bun w tle, na żądanie, a następnie wykonuje wskazane polecenie
:::

Widzisz? `x pkgx` automatycznie przygotowuje środowisko `bun` w tle, na żądanie, a następnie wykonuje twoje polecenie `bun --eval '...'`. Cały proces nie wymaga żadnego ręcznego pobierania, instalowania ani konfigurowania zmiennych środowiskowych. Używasz i idziesz dalej, nie zostawiając śladów — twój system pozostaje czysty i uporządkowany. To idealne rozwiązanie do szybkich testów, uruchamiania skryptów lub używania konkretnych wersji narzędzi w różnych projektach!

## Dynamiczne środowisko: wczytywanie na żądanie, dodawaj w miarę potrzeb

Czasem zdarza się, że musisz tymczasowo użyć wszystkich poleceń danego narzędzia w bieżącej sesji shella, a nie tylko uruchomić jedno polecenie. Na przykład chcesz swobodnie korzystać z potężnego narzędzia do wyszukiwania rozmytego `fzf` w bieżącym terminalu. `x pkgx` obsługuje to z łatwością:

```sh
eval "$(x pkgx +fzf)"
```

Po wykonaniu tego polecenia `pkgx` sprytnie dodaje `fzf` do twojego bieżącego środowiska shella. Możesz teraz bezpośrednio wpisywać polecenia `fzf` i korzystać ze wszystkich jego możliwości, tak jakby był zainstalowany w systemie. Po zamknięciu tego shella albo otwarciu nowego to tymczasowe wzbogacenie środowiska znika, nie wprowadzając trwałych zmian w systemie. Takie podejście oparte na "wczytywaniu na żądanie" jest jednocześnie elastyczne i bezpieczne.

::: tip
Użyj `eval "$(x pkgx +fzf)"`, aby tymczasowo dodać narzędzia do bieżącego środowiska shella
:::

---

Moduł `x pkgx` otwiera drzwi do nowego świata wygodnego i wydajnego używania narzędzi. Niezależnie od tego, czy chodzi o interaktywne odkrywanie, natychmiastowe uruchamianie, dynamiczne wzbogacanie środowiska, czy bezproblemową integrację z natywnymi poleceniami, jego celem jest uproszczenie twojego przepływu pracy i skupienie się na tym, co naprawdę ważne — tworzeniu! Wypróbuj `x pkgx` i doświadcz przyszłości narzędzi wiersza poleceń!
