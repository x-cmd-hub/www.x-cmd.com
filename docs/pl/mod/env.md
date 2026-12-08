---
url: /pl/mod/env.md
---
# x env

Zarządzanie pakietami, środowiskami uruchomieniowymi języków programowania i narzędziami CLI w środowisku użytkownika, z obsługą przełączania między wersjami, użycia tymczasowego, wstrzykiwania zmiennych środowiskowych i czyszczenia


::: tip
Wpisz polecenie `x env use`, aby użyć interaktywnej aplikacji modułu env.
:::


## Przykłady

Użyj interaktywnej aplikacji do przeglądania i pobierania pakietów

```sh
x env
```

Wypisz wszystkie dostępne wersje node

```sh
x env ls -a node
```

Użyj domyślnej wersji node w bieżącej sesji powłoki

```sh
x env try node
```

Skonfiguruj używanie domyślnej wersji node w bieżącym środowisku użytkownika

```sh
x env use node
```

Usuń zainstalowane oprogramowanie za pomocą aplikacji interaktywnej

```sh
x env gc
```

Uruchom plik helloworld.js za pomocą node v18.12.0

```sh
x env exec node=v18.12.0 -- node helloworld.js
```
## Wprowadzenie



Moduł `env` opiera się na module `pkg` (module zarządzania pakietami X). To narzędzie do zarządzania środowiskami deweloperskimi i zależnościami, zaprojektowane tak, by globalnie zarządzać wersjami i środowiskami całego oprogramowania, wtyczek i języków pobranych przez `x`.



Zaobserwowaliśmy, że większość popularnych narzędzi do zarządzania środowiskiem jest dostosowana do konkretnych języków, takich jak nvm dla node, rvm dla Rubiego czy pyenv dla Pythona. Różne języki wymagają instalowania różnych narzędzi, co komplikuje sprawę i zwiększa krzywą uczenia się.



W tym kontekście opracowaliśmy własny moduł zarządzania środowiskami. Dzięki `env` deweloperzy mogą jednocześnie zarządzać wieloma językami i oprogramowaniem pobranym przez `x`. Pozwala to wygodnie przełączać konfiguracje środowiska między różnymi projektami, zapewniając izolację projektów i ułatwiając udostępnianie zależności.



W implementacji modułu `env` skupiliśmy się nie tylko na wzorcowaniu się obecnymi narzędziami do zarządzania środowiskami, ale też na osiągnięciu szybkiego użycia i przełączania między wersjami w kontekście nieglobalnym, integrując się z modułami `advise` i `tui` dla lepszego wrażenia użytkownika.



## Realizacja środowisk globalnych i nieglobalnych



**Środowisko globalne:**

Używamy dowiązań symbolicznych, aby zapewnić, że środowisko jest używane w bieżącej i przyszłych sesjach. Możesz użyć `x env use {candidate}` lub `x env use {candidate}={version}`, aby je włączyć.



**Środowiska nieglobalne:**
1. Pierwszy typ środowiska nieglobalnego dodaje zmienne środowiskowe i działa tylko w bieżącej sesji. Możesz użyć `x env try {candidate}` lub `x env try {candidate}={version}`, aby je włączyć.
2. Drugi tryb nieglobalny jest przypisany do konkretnego projektu lub pliku i używa określonego środowiska tylko przy wykonywaniu tego projektu lub pliku. Opiera się na zapisie i przywracaniu. Możesz użyć `x env exec {candidate}={version} -- {command}`, aby je włączyć.
3. Dodatkowo udostępniamy nieglobalny sposób wstrzykiwania zmiennych środowiskowych do funkcji. Możesz użyć `x {candidate}`, aby je włączyć.



## Podobne rozwiązania (w trzech kategoriach)


- **Bez potrzeby uprawnień, instalacja w katalogu użytkownika:**
   - Przykłady:
      1. `pkg/env` w `x-cmd`
      2. [asdf](https://github.com/asdf-vm/asdf)
      3. [scoop](https://github.com/ScoopInstaller/Scoop)
   - Zalety:
      1. Nie trzeba uprawnień roota ani specjalnych przywilejów, co znacząco podnosi bezpieczeństwo systemu.
      2. Ograniczone do bieżącego użytkownika, a nawet do bieżącej sesji powłoki, co zwiększa stabilność systemu.
      3. Pozwalają na współistnienie wielu wersji i kombinacji oprogramowania.
   - Wady:
      1. Jeśli w systemie jest wielu użytkowników, to samo oprogramowanie trzeba zainstalować osobno dla każdego z nich, co zajmuje więcej miejsca. `pkg/env` może zaoferować dodatkowe mechanizmy, aby osiągnąć peien stopień współdzielenia, zachowując bezpieczeństwo.
      2. Niektóre oprogramowanie może stracić na wydajności lub wygodzie, ponieważ nie korzysta z bibliotek systemowych i określonych systemów.
      3. Kompilacja opiera się na zależnościach ścieżek względnych, co wymaga poprawek dla klasycznego oprogramowania z dynamicznie linkowanymi bibliotekami i może wprowadzić nieznane błędy.
   - Zalety uzupełniające w stosunku do Scoop i Asdf:
      - Można używać w ash i dash, czyli są zgodne z Alpine.
      - Zoptymalizowane pod pobieranie z sieci w Chinach.
      - Oferują dodatkowe specjalne zalety w połączeniu z innymi modułami x-cmd.
   - W związku z tym wprowadziliśmy te dwa moduły, pozwalając użytkownikom szybko instalować i używać asdf oraz scoop, a także dodaliśmy uzupełnianie poleceń.
      1. asdf - Kliknij, aby zobaczyć nasze starania nad modułem asdf.
      2. scoop: warto wspomnieć, że scoop jest napisany w PowerShell. Użytkownicy mogą instalować oprogramowanie podobne do windowsowego bezpośrednio przy użyciu modułu scoop w WSL albo gitbash.


- **Sam menedżer wymaga instalacji z uprawnieniami, ale oprogramowanie już nie:**
  1. chocolatey
     - Udostępniamy moduł `choco`, oddając hołud pierwszemu menedżerowi pakietów dla Windows, którego używałem (2016).
  2. nix, guix, brew:
     - Nix, Guix i Brew to bardzo udane i wpływowe rozwiązania, a x-cmd będzie się od nich wciąż uczył.
     - Lepsze wrażenia użytkownika w regionie Chin dzięki [modułowi proxy](/pl/mod/proxy.md).
     - Ujednolicone nazewnictwo popularnych pakietów dzięki [modułowi install](/pl/install/.md), co odciąża deweloperów pracujących w różnych systemach.


- **Wbudowane w system menedżery pakietów (wymagają instalacji z uprawnieniami):**
   - apk, apt, dnf, yum
   - pacman, msys2
   - port/macport
   - apk
   - Planujemy przyjrzeć się tym rozwiązaniom. Jak wspomniano wcześniej, będziemy pomagać użytkownikom w korzystaniu z [modułu proxy](/pl/mod/proxy.md) i [modułu install](/pl/install/.md) dla lepszego wrażenia.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x env try](/pl/mod/env/try.md) | Tymczasowo użyj wskazanego pakietu w bieżącej sesji powłoki. Oparte na `x pkg try`. |
| [x env untry](/pl/mod/env/untry.md) | Usuń wskazany pakiet z bieżącej sesji powłoki. Oparte na `x pkg untry`. |
| [x env use](/pl/mod/env/use.md) | Dodaj wskazany pakiet do środowiska użytkownika. Oparte na `x pkg use`. |
| [x env unuse](/pl/mod/env/unuse.md) | Usuń wskazany pakiet ze środowiska użytkownika. Oparte na `x pkg unuse`. |
| [x env upgrade](/pl/mod/env/upgrade.md) | Zaktualizuj pakiety w środowisku użytkownika do wersji 'default'. Oparte na `x pkg upgrade`. |
| [x env boot](/pl/mod/env/boot.md) | Wstrzyknij odpowiednie zmienne środowiskowe do wskazanej aplikacji pkg. Na przykład JAVA_HOME dla java |
| [x env unboot](/pl/mod/env/unboot.md) | Wyczyść zmienne środowiskowe wstrzyknięte poleceniem `env boot` |
| [x env gc](/pl/mod/env/gc.md) | Odinstalowuje wskazany pakiet (jeśli istnieje), nie wpływając na aktywne pakiety ani zależności, a następnie usuwa osierocone pakiety, zwalniając miejsce na dysku. |
| [x env --app](/pl/mod/env/--app.md) | Użyj interaktywnej aplikacji do przeglądania i instalowania pakietów |
| [x env ls](/pl/mod/env/ls.md) | Wypisz wersje-kandydatów używane lub dostępne |
| [x env ll](/pl/mod/env/ll.md) | Wyświetl wszystkie pakiety oprogramowania i ich klasyfikacje |
| [x env la](/pl/mod/env/la.md) | Wypisz wszystkie dostępne wersje wskazanego pakietu |
| [x env depend](/pl/mod/env/depend.md) | Sprawdź zależności pakietów |
| [x env which](/pl/mod/env/which.md) | Wyświetl ścieżkę zainstalowanych poleceń |
| [x env exec](/pl/mod/env/exec.md) | Uruchom plik wykonywalny za pomocą wskazanej aplikacji pkg |
| [x env var](/pl/mod/env/var.md) | Utwórz kopię zapasową lub przywróć środowisko |
