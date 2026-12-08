---
url: /pl/mod/asdf/cookbook-1.md
---

# x asdf - Opanuj środowiska wielowersyjne bez wysiłku

Jako pasjonat wiersza poleceń — czy zdarzało Ci się zmagać z zarządzaniem różnymi wersjami języków i narzędzi deweloperskich w różnych projektach? Ruby, Node.js, Python, Java... Każdy projekt może mieć własne wymagania co do wersji. Ręczne przełączanie i konfigurowanie jest nie tylko uciążliwe, ale też podatne na błędy. Teraz, z `x asdf`, cała ta układanka staje się prosta!

Samo `asdf` to potężny, rozszerzalny menedżer wersji, a moduł `asdf` w x-cmd buduje na nim, starannie go dopracowując i rozszerzając, by dać Ci płynniejsze i bardziej intuicyjne doświadczenie w wierszu poleceń. Pożegnij się z długimi poleceniami i złożoną konfiguracją. Niech `x asdf` stanie się Twoim sprawnym asystentem w zarządzaniu środowiskami deweloperskimi!

<Terminal demo="/mod/asdf.cn.json" size="large" />

## Interaktywne przeglądanie: Twój osobisty menedżer oprogramowania

Gdy po raz pierwszy uruchomisz `x asdf`, zachowa się ono jak inteligentny menedżer oprogramowania. Jeśli `asdf` nie jest jeszcze zainstalowane w Twoim systemie, `x-cmd` grzecznie o to zapyta i automatycznie pobierze oraz zainstaluje je za Ciebie.

```sh
x asdf
```

::: tip
Jeśli chcesz tylko przejrzeć możliwości `x asdf`, po prostu uruchom `x asdf`, aby otworzyć interfejs interaktywny
:::

Gdy wszystko będzie gotowe, `x asdf` pokaże Ci przejrzysty interfejs interaktywny. Możesz w nim łatwo przeglądać całe oprogramowanie obsługiwane przez `asdf` i używać wyszukiwania rozmytego, aby szybko znaleźć potrzebne narzędzia. Niezależnie od tego, czy chcesz zainstalować najnowszy Node.js, czy konkretną wersję Pythona, wystarczy zaznaczyć strzałkami góra-dół i nacisnąć Enter. `x asdf` zajmie się dalszą instalacją i konfiguracją.

![x asdf](/pl/image/mod/asdf.1_1.webp)

Ten interfejs interaktywny uwalnia Cię od zapamiętywania żmudnych nazw wtyczek i numerów wersji. Zarządzaj narzędziami deweloperskimi tak łatwo, jak przeglądasz sklep z aplikacjami.

## Gotowe jednym kliknięciem: łatwa instalacja i przełączanie

Zmęczyły Ci się kolejne kroki `plugin add`, `install`, `global`? Polecenie `use` w `x asdf` łączy wszystkie te kroki w jeden! Chcesz zainstalować i globalnie używać najnowszej wersji `nodejs` w swoim systemie? Wystarczy jedna linia:

```sh
x asdf use nodejs
```

`x asdf` automatycznie pomoże Ci:

1.  Dodać wtyczkę `nodejs` dla `asdf`.
2.  Zainstalować najnowszą stabilną wersję `nodejs`.
3.  Ustawić nowo zainstalowaną wersję jako domyślną globalnie.

::: tip
Możesz też wskazać numer wersji, na przykład `x asdf use nodejs 18.17.0`
:::

Cały proces przebiega płynnie, więc możesz skupić się na kodzie, a nie na szczegółach konfiguracji środowiska.

## Sprzątanie: odinstalowanie jest równie proste

Gdy narzędzie lub wersja nie są już potrzebne, sprzątanie może być równie proste. `x asdf` udostępnia polecenie `unuse`, które pozwala jednym kliknięciem odinstalować wskazane oprogramowanie wraz z jego wtyczką `asdf`. Na przykład, aby odinstalować wcześniej zainstalowany `nodejs`:

```sh
x asdf unuse nodejs
```

`x asdf` czysto usuwa wszystkie zainstalowane wersje `nodejs` i kasuje powiązane informacje o wtyczce `asdf`. Utrzymanie środowiska deweloperskiego w czystości i porządku nigdy nie było łatwiejsze.

## Precyzyjna kontrola: aktywacja i dezaktywacja

`asdf` zarządza różnymi wersjami plików wykonywalnych za pomocą katalogu `shims` i zmiennych środowiskowych. `x asdf` automatycznie aktywuje `asdf` przy pierwszym użyciu, co oznacza, że wersje zainstalowane przez `asdf` będą miały pierwszeństwo w systemie.

Czasem jednak chcesz tymczasowo wyłączyć zarządzanie przez `asdf` i korzystać z wersji narzędzi zainstalowanych w systemie lub w inny sposób. Przydaje się wtedy parametr `--deactivate`:

```sh
x asdf --deactivate
```

Po wykonaniu tego polecenia ścieżka `shims` asdf zostaje usunięta ze zmiennej środowiskowej `PATH`. Oprogramowanie zainstalowane przez `asdf` nie będzie już bezpośrednio dostępne w bieżącej sesji terminala (chyba że podasz pełną ścieżkę). To daje większą elastyczność w zarządzaniu środowiskiem. Gdy będziesz chciał ponownie włączyć `asdf`, wystarczy uruchomić `x asdf --activate`.

---

`x asdf` to więcej niż zwykłe opakowanie `asdf`. Dzięki inteligentnemu interfejsowi interaktywnemu oraz wygodnym poleceniom `use` / `unuse` mocno upraszcza złożoność zarządzania środowiskami wielowersyjnymi. Niezależnie od tego, czy jesteś doświadczonym deweloperem, czy dopiero zaczynasz pracę w wierszu poleceń, `x asdf` pomoże Ci sprawniej i eleganciej zarządzać narzędziami deweloperskimi. Otwórz terminal, wpisz `x asdf` i rozpocznij wydajną podróż rozwojową!
