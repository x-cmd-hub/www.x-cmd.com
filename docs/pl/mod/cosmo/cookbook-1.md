---
url: /pl/mod/cosmo/cookbook-1.md
---

# C: „skompiluj raz, uruchom wszędzie"? Ostateczne rozwiązanie dla deweloperów C | Cosmopolitan

We współczesnym wytwarzaniu oprogramowania **budowanie i dystrybucja międzyplatformowa** zawsze były trudnym problemem, którego nie da się do końca rozwiązać. Wiele języków i frameworków oferuje możliwości międzyplatformowe, ale większość wymaga poświęcenia wydajności albo polegania na dużych środowiskach uruchomieniowych. Języki systemowe o wysokiej wydajności, takie jak C/C++, choć niezastąpione w kontroli niskiego poziomu i efektywności wykonania, wymagają żmudnych procesów kompilacji i pakowania dla wielu platform.

**Biblioteka Cosmopolitan C** (w skrócie Cosmopolitan lub Cosmo) powstała właśnie w tym kontekście. Rozwinięta przez Justine Tunney, jej celem jest kompilowanie programów w C do specjalnego formatu binarnego — APE (Actually Portable Executable). Pliki w tym formacie działają natywnie na **Windows, Linux, macOS, FreeBSD, OpenBSD, NetBSD, a nawet BIOS**, naprawdę realizując zasadę „skompiluj raz, uruchom wszędzie".

## Główna wartość Cosmopolitan

Cosmopolitan rozwiązuje przede wszystkim następujące problemy:

::::ul
:::li **Ujednolicona dystrybucja**: deweloperzy muszą zbudować tylko jeden plik binarny, który działa bezpośrednio na wielu systemach operacyjnych, co obniża koszt utrzymania wieloplatformowych systemów budowania.
:::li **Brak zależności**: nie potrzeba maszyny wirtualnej ani interpretera — generowane są natywne pliki binarne, lżejsze i bardziej wydajne.
:::li **Gwarancja wydajności**: w porównaniu z innymi implementacjami libc Cosmopolitan stosuje optymalizacje wektorowe w podstawowych bibliotekach, takich jak obsługa ciągów znaków, a popularne narzędzia CLI potrafią osiągać nawet wyższą wydajność.
:::

:::
:::
::::

## Uruchamianie aplikacji Cosmopolitan

Aby obniżyć barierę wejścia w korzystanie z Cosmopolitan, **x-cmd** udostępnia moduł `x cosmo`, który daje ujednolicone możliwości uruchamiania, instalowania i zarządzania aplikacjami skompilowanymi przez Cosmopolitan. W porównaniu z ręcznym pobieraniem i wywoływaniem plików APE `x cosmo` jest bliższy przyzwyczajeniom codziennego użytkowania i pozwala szybko poznać aplikacje Cosmo oraz nimi zarządzać.

### 1. Podstawowe uruchomienie

Najprostsze użycie `x cosmo` to bezpośrednie uruchomienie aplikacji skompilowanej przez Cosmopolitan. Na przykład uruchomienie Lua:

```bash
x cosmo lua [args]
```

Przy pierwszym uruchomieniu narzędzie automatycznie pobierze loader APE i zapisze go w lokalnej pamięci podręcznej, a następnie uruchomi program. Użytkownik nie musi martwić się o wewnętrzny format binarny ani problemy ze zgodnością.

Program można też wybrać w trybie interaktywnym:

```bash
x cosmo
```

Po wejściu do interfejsu TUI możesz wybrać aplikację Cosmo do uruchomienia za pomocą klawiatury.


### 2. Instalacja i wdrażanie

W odróżnieniu od samego uruchamiania, `x cosmo` obsługuje również instalowanie programów do wskazanych katalogów lub do PATH, aby używać ich długoterminowo.

::::ul
:::li Zainstaluj Lua do wskazanego katalogu:

```bash
x cosmo -i lua ~/tools
```

Dzięki temu użytkownik znajdzie plik wykonywalny Lua w `~/tools`.

:::li Wybierz katalog instalacji w PATH i umieść `make`:

```bash
x cosmo -i make
```

Narzędzie interaktywnie wypisuje wszystkie katalogi z PATH. Po wybraniu katalogu program automatycznie instaluje `make`, gotowy do natychmiastowego użycia.
:::

Takie podejście sprawdza się szczególnie w środowiskach zespołowych, gdzie deweloperzy mogą szybko wdrożyć zestaw typowych narzędzi na swoich maszynach deweloperskich lub w kontenerach.


:::
::::

### 3. Zarządzanie środowiskiem globalnym

`x cosmo` udostępnia funkcje podobne do menedżera pakietów, pozwalając dodawać aplikacje do środowiska globalnego i usuwać je z niego.

::::ul
:::li Dodaj narzędzie do środowiska globalnego:

```bash
x cosmo --use lua
```

:::li Usuń ze środowiska globalnego:

```bash
x cosmo --unuse lua
```
:::

Dzięki temu użytkownik może wygodnie włączać lub wyłączać aplikację w całym systemie, bez ręcznej modyfikacji PATH.


:::
::::

### 4. Lokalizacja programu i odpytywanie informacji

::::ul
:::li Odpytaj ścieżkę instalacji aplikacji:

```bash
x cosmo --which lua
```

:::li Wyświetl wszystkie dostępne aplikacje interaktywnie:

```bash
x cosmo --ls
```

:::li Wypisz wszystkie obsługiwane aplikacje Cosmo:

```bash
x cosmo --ll
```

:::li Zobacz informacje o autorze Cosmopolitan:

```bash
x cosmo --author
```
:::

Te funkcje sprawiają, że `x cosmo` jest jednocześnie runnerem narzędzi i „indeksatorem aplikacji Cosmo", pomagając użytkownikom szybko odnaleźć i zrozumieć aplikacje.


:::
:::
:::
::::

### 5. Przykłady scenariuszy użycia

::::ul
:::li **Szybkie poznanie aplikacji międzyplatformowych**: nowi użytkownicy mogą po prostu użyć `x cosmo <bin>`, aby wypróbować program międzyplatformowy bez żadnych zależności.
:::li **Środowisko deweloperskie zespołu**: zespoły mogą użyć `x cosmo -i`, aby zbiorczo zainstalować narzędzia (takie jak `make`, `vim`, `lua`), unikając niespójności środowiska wynikających z różnic między systemami operacyjnymi.
:::li **Sporadyczne użycie narzędzi**: przy programach potrzebnych od czasu do czasu możesz włączyć `x cosmo --use` globalnie, a potem wyłączyć `x cosmo --unuse`, unikając zaśmiecania środowiska.
:::li **Środowiska kontenerowe i CI/CD**: przy budowaniu obrazów kontenerowych lub potoków CI/CD możesz instalować pliki binarne bezpośrednio przez `x cosmo`, co zmniejsza liczbę warstw zależności i poprawia lekkość obrazu.
:::


:::
:::
:::
::::

## Typowe scenariusze zastosowania

1. **Dystrybucja międzyplatformowa**
   Aplikacje Cosmo skompilowane przez deweloperów mogą być dostarczane użytkownikom bezpośrednio. W połączeniu z zarządzaniem przez `x cosmo` nie trzeba rozróżniać systemów operacyjnych, co znacząco obniża koszty wydania i utrzymania.

2. **Badania i edukacja**
   Nauczyciele mogą szybko udostępniać narzędzia eksperymentalne przez `x cosmo`, zapewniając studentom spójne wyniki uruchomienia w różnych systemach.

3. **Obsługa i reagowanie na awarie**
   Osoby odpowiedzialne za operacje mogą szybko instalować potrzebne narzędzia (takie jak `curl`, `vim`) na różnych platformach przez `x cosmo`, bez zajmowania się skomplikowanymi zależnościami — co sprawia, że rozwiązanie nadaje się do sytuacji awaryjnych.
