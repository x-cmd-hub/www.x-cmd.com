---
url: /pl/start/pkg-management.md
---

# X-CMD PKG — wprowadzenie i porównanie

Oprócz pełnego wykorzystania potężnych możliwości POSIX Shell, AWK i szeregu narzędzi preinstalowanych w systemach Unix, moduły X-CMD korzystają z licznych potężnych narzędzi zewnętrznych (takich jak jq, yq, jj, fzf itd.).

Chcemy rozwiązać problem pobierania i instalowania tych zewnętrznych zależności bezpośrednio — w sposób bezpieczny i przy minimalnym wpływie na środowisko. Nie zostawiamy instalacji zależności użytkownikom, a tym bardziej nie chcemy zmuszać do tego użytkownika root.

W ciągu ostatnich trzech lat rozwoju przebadano wiele rozwiązań mainstream. Poniższe porównania nie mają na celu wskazania, które z nich jest lepsze — ich celem jest przedstawienie filozofii projektowej pkg oraz scenariuszy, w których sprawdza się.

## Charakterystyka i filozofia projektowa [`x pkg`](/pl/pkg/.md)

<!-- > [Wprowadzenie do metadanych pkg](/pl/pkg/meta.md) · [Źródła oprogramowania pkg](/pl/pkg/source.md) · [Szczegóły implementacji pkg](/pl/pkg/impl.md) -->

::::ul
:::li Obsługa wieloplatformowa
Dostępne w Windows, Linux, macOS (obsługa systemów BSD planowana na później)
:::

:::li Ograniczona liczba pakietów i wersji
Oszczędność nakładu pracy na wdrożenie monitorowania łańcucha dostaw:

- Minimalna liczba pakietów przy pokryciu typowych scenariuszy programistycznych i administracyjnych
- Minimalna liczba wersji przy pokryciu aktywnie utrzymywanych wersji mainstream
- Oprogramowanie i wersje nieobjęte przez pkg obsługujemy, wprowadzając inne ekosystemy
:::

:::li Mniejsze narzuty
Mniejsze narzuty przy pobieraniu, ładowaniu i uruchamianiu
:::

:::li Minimalizacja zmian w środowisku
Minimalizacja zmian w środowisku; jeśli zmiany są nieuniknione, wyraźnie je opisujemy, aby nie zaskakiwać (zasada: bez niespodzianek).
:::
::::

## [`x pkg`](/pl/pkg/.md) a systemowi menedżerom pakietów

Systemowi menedżerowie pakietów to apt, dnf/yum, pacman itd., dostarczane przez dystrybutorów systemów.

::::ul
:::li Zalety zarządzania pakietami systemowymi
1. Stosunkowo stabilne i niezawodne, najlepiej zintegrowane z systemem operacyjnym
2. x-cmd wzbogaca już codzienne użycie w formie modułów: [apt](/pl/mod/apt.md)/[yum](/pl/mod/yum.md)/[dnf](/pl/mod/dnf.md)/[pacman](/pl/mod/pacman.md)
:::
::::

### Ograniczenia zarządzania pakietami systemowymi

::::ul
:::li Wymaga uprawnień root
- W scenariuszach produkcyjnych uprawnienia root bywają niedostępne albo ich użycie jest odradzane
- Aktualizacja oprogramowania A może przy okazji zaktualizować cały szereg zależności systemowych B, C, D, a takie aktualizacje zależności mogą wywołać awarie już zainstalowanego oprogramowania, co zwiększa liczbę czynników zaburzających stabilność systemu
- W scenariuszach operacyjnych obserwowaliśmy problemy z oprogramowaniem spowodowane aktualizacjami zależności systemowych — niestety zdarzały się podczas dostawy albo prezentacji u klienta
- Nie warto narażać zależności systemowych na zmiany dla jq, fzf czy traceroute
- Wysokie ryzyko przekłada się na niską efektywność pracy
:::

:::li Przestarzałe wersje systemowe
Weźmy fzf — najnowsza wersja z 9 października 2024 r. to <u>0.55.0</u>:

| System | Wersja fzf |
|--------|-------------|
| ubuntu 22.04 (LTS, wsparcie do 2027) | 0.29.0 |
| ubuntu 24.04 | 0.44.1 |

- Aktualizacje różnego oprogramowania w różnie pozycjonowanych dystrybucjach to efekt kompromisów między pozycjonowaniem scenariusza a kosztem wydania i recenzji
- Różne scenariusze użycia wymagają różnych, najlepiej dopasowanych metod instalacji; uwzględnianie tej różnorodności generuje koszty, a [x install](/pl/install/.md) powstało po to, by je obniżyć
- Zbyt stare wersje oprogramowania obniżają efektywność pracy i sprawiają, że użytkownicy trafiają na znane błędy
- Niespójność generuje wiele potencjalnych błędów i problemów w użyciu: nieobsługiwane parametry w narzędziach pośrednich skryptów, nieznane błędy parametrów napotkane przez użytkowników, trudne do odtworzenia awarie spowodowane wycofaniem parametru
:::
::::

### Podsumowanie

Szczegóły tych narzędzi to nie jest miejsce, które chcesz stracić w pracy. x-cmd pkg, zajmując jedynie miejsce w katalogu HOME, potrafi:

- Utrzymać spójne wersje narzędzi w danym momencie
- Używać nowych funkcji nowszych wersji w bezpiecznych warunkach
- Ograniczyć trafianie na znane błędy starych wersji

## [`x pkg`](/pl/pkg/.md) a nix | brew

1. Niedostępne w Windows
2. Choć do użycia uprawnienia root nie są potrzebne, instalacja ich wymaga
3. Personel operacyjny nie dysponuje uprawnieniami root albo musi ograniczać ich użycie, aby nie wpływać na zależności systemowe; naturalnie więc nie da się zainstalować nix i brew w środowiskach docelowych
4. Narzut instalacji jest dość duży, przez co nie nadaje się do małych kontenerów

## [`x pkg`](/pl/pkg/.md) a [pixi](/pl/mod/pixi.md) | [asdf](/pl/mod/asdf.md) | [pkgx](/pl/mod/pkgx.md)

| cecha | pixi | [`x pkg`](/pl/pkg/.md) | asdf |
| --- | --- | --- | --- |
| Język implementacji | rust | posix shell | bash |
| Rozmiar skompresowanego wydania i zależności | 10MB | poniżej 1.5MB | 3.3MB |
| Łącznie oprogramowania | 30000+ | 600+ | 800+ |
| alpine container | Wiele typowych narzędzi nie działa | Wszystkie działają z wyjątkiem kilku narzędzi | Nie działa, wymaga instalacji bash i git |
| Utrzymanie ekosystemu | conda, komercyjne i społecznościowe | zespół x-cmd | społecznościowe |

### Uwagi do porównania

::::ul
:::li Wskaźnik Alpine
- Duża liczba użytkowników kontenerów Alpine, dlatego użyteczność w kontenerach Alpine to kluczowy wskaźnik projektowy
- Teoretycznie użytkownicy kontenerów nie powinni wchodzić do kontenerów, aby wykonywać operacje; w praktycznych scenariuszach testowania i rozwoju trudno jednak tego uniknąć
:::

:::li Pixi
- Pixi opiera się na ekosystemie conda: duża liczba, wysoka jakość
- Napisane w Rust: świetny rozmiar, szybkość uruchamiania i wrażenia użytkownika
- Największy obecnie problem Pixi to brak możliwości użycia wielu typowych narzędzi w Alpine (na przykład jq)
- Ekosystem conda jest niedostępny w OpenBSD, FreeBSD i NetBSD — a to zawsze było celem x-cmd pkg
- Obecnie x-cmd traktuje pixi jako uzupełnienie pkg: niektóre moduły x-cmd korzystają z narzędzi dostępnych w pixi, takich jak [btop](/pl/mod/btop.md) czy [htop](/pl/mod/htop.md), a tych pakietów i narzędzi x-cmd pkg nie wprowadza
:::

:::li pkgx
- Świetne narzędzie, zainicjowane przez autora Brew, napisane w Typescript
- Łącznie około 1500+ pakietów
- Największy problem: nie działa w Windows ani Alpine
- Dostarcza moduł pkgx, który pomaga zainteresowanym użytkownikom szybko zainstalować i włączyć narzędzie, z dodatkowym TUI
:::
::::

### Komplementarność z powyższymi ekosystemami i wytyczne rozwoju

Oprogramowanie w tej sekcji jest najbliższe scenariuszom docelowym i filozofii projektowej x-cmd pkg. Wytyczne na przyszłość:

1. Kontrolujemy zakres zarządzania w pkg; oprogramowanie w pełni obsługiwane przez pixi/conda i pkgx nie trafi do pkg, o ile spełniony jest punkt 2 poniżej
2. Obniżamy koszt wyboru użytkownika:
   - Wzmacniamy [x install](/pl/install/.md), ujednolicamy nazwy narzędzi i pakietów, pokazujemy wszystkie metody instalacji w jednym miejscu
   - Poprzez pakowanie w moduły kompleksowo oceniamy i stosujemy najlepsze, najszybsze i najbezpieczniejsze metody użycia
   - Chyba że istnieją istotne czynniki, takie jak wpływ na środowisko systemowe czy bezpieczeństwo, staraj się nie pozostawiać użytkownikowi wątpliwości, czy pakiet xx lepiej obsłużyć przez pkg, pixi, czy pkgx

### asdf

**Mając asdf za wzorcowy przykład — dlaczego rozwijać x-cmd pkg**

::::ul
:::li Zależność od bash
asdf jest napisany w bash i wymaga basha w środowisku
:::

:::li Zależność od git
Instalacja asdf zależy od git:

- asdf jest ukierunkowany na scenariusze programistyczne, więc zależność od git to technicznie rozsądna decyzja
- x-cmd zakłada scenariusze operacyjne:
  - Git rzadko jest preinstalowany na maszynach operacyjnych — zakładane minimalne środowisko to obraz Alpine
  - W 2022 r. nie znaleziono przenośnego rozwiązania dla gita ani dojrzałej alternatywy — aż pojawiły się projekty jj i pixi; obecnie [moduł asdf](/pl/mod/asdf.md) rozwiązuje problem zależności od gita w oparciu o to
  - By zainstalować narzędzie o wielkości poniżej <u>1MB</u>, pobieramy i instalujemy <u>40MB+</u> gita — taki narzut jest dość duży
:::

:::li Problemy z siecią
Metadane asdf zarządza git, a wiele adresów pobierania pakietów znajduje się poza Chinami; dlatego trudno przyspieszyć sieć dla regionu Chin.
:::
::::

**x-cmd udostępnia [moduł asdf](/pl/mod/asdf.md)**, który poprawia wygodę pracy z asdf

1. Udostępnia TUI, w którym użytkownik może przeglądać pakiety i narzędzia oraz je instalować
2. Gdy w lokalnym środowisku nie ma gita, x-cmd używa pkg, aby pobrać jj i zastąpić zależność asdf od gita:
   - Nie instaluje jj, aby ograniczyć wpływ na środowisko
   - Jeśli chcesz użyć jj bezpośrednio w bieżącym środowisku, skorzystaj z `x env try jj`; jeśli chcesz zainstalować w przestrzeni bieżącego użytkownika, użyj `x env use jj`
3. Po aktywacji modułu asdf x-cmd automatycznie wczytuje konfigurację asdf, więc użytkownik nie musi już zarządzać kodem startowym asdf w plikach konfiguracyjnych shella

**Unikalna wartość asdf**

Wewnętrzna implementacja asdf korzysta z nvm/rbenv/pyenv, dzięki czemu rozpoznaje ich pliki konfiguracyjne:

- Wymienione narzędzia mają już rzeszę użytkowników programistów
- Narzędzie env w x-cmd nie obsługuje takich plików konfiguracyjnych; asdf będzie wygodnym i skutecznym narzędziem all-in-one
- Obecnie x-cmd nie korzysta z pakietów i narzędzi asdf poza modułem asdf

:::details Inne metody użycia {open}
1. Użyj bezpośrednio `x install asdf`, aby zainstalować asdf
2. Jeśli środowisko nie ma gita, którego wymaga asdf, x-cmd zainstaluje go własnym systemem zarządzania pakietami, nie wpływając na środowisko globalne
3. Dedykowany moduł asdf: użyj bezpośrednio `x asdf`; jeśli moduł asdf nie jest dostępny lokalnie, automatycznie uruchomi oficjalną instalację asdf
:::

## Inne ciekawe kierunki

::::ul
:::li wasm
- Uważnie śledzimy postęp wasm
- x-cmd dodał [wasmer](/pl/pkg/wasmer.md), [wasmedge](/pl/pkg/wasmedge.md) i [wasmtime](/pl/pkg/wasmtime.md)
- Obecny rozmiar środowiska uruchomieniowego wasm nie jest mały, a uruchamianie i samo działanie są wciąż przeciętne
- Ujednolicony model bezpieczeństwa działający na wszystkich platformach to najważniejsza zaleta wasm — czekamy na to
:::

:::li cosmo
[cosmo](/pl/mod/cosmo.md) opracował legendarny inżynier [Justine Tunney](https://justine.lol) — niezwykły i bardzo kompletny projekt, który w ostatnich latach pięknie rośnie.

Niedawno dodano moduł o tej samej nazwie:
- Integruje wybrane funkcje, rozwiązujące typowe problemy przy pracy z systemem cosmo
- Automatyczne pobieranie i rozwiązania dla instalacji aplikacji cosmo globalnie i systemowo
- Udostępnia interaktywną aplikację TUI oraz podpowiadanie poleceń

Obecny ekosystem [cosmo](/pl/mod/cosmo.md) obejmuje ponad 100 popularnych narzędzi.
:::

:::li Kontenery i technologie izolacji
Kontenery (docker, podman, bwrap) oraz chroot/proot:
- To świetne narzędzia i technologie, ale działają wyłącznie w Linux
- Stale śledzimy kontenery bez uprawnień root
- x-cmd pokazał w modułach możliwości tych narzędzi
:::
::::

## Moduł [x install](/pl/install/.md) pozwala wybrać spośród wszystkich powyższych metod instalacji

1. Początkowo zebrał wszystkie oficjalne skrypty instalacyjne w formie `curl | sh`, aby nie musieć za każdym razem szukać na stronach producentów i wklejać poleceń
2. Następnie planowano ujednolicić nazwy całego popularnego oprogramowania, które te narzędzia potrafią instalować (nie wszystkiego), a potem włączyć je do modułu install
3. Użyj bezpośrednio `x install <software-name>`, aby zainstalować oprogramowanie
4. Podczas instalacji wyświetla odpowiednie metody dla bieżącego systemu, a użytkownik wybiera właściwą
5. Praca jest obszerna, ale stopniowo jest porządkowana

## Dalsza lektura

- Interaktywny przegląd wszystkich zebranych pakietów: [interaktywna lista pkg](/pl/pkg/.md)
- [install](/pl/install/.md) — ujednolicony katalog oprogramowania i odpowiadające mu dane
- [Zgłoś nowy pakiet](/pl/pkg/submit.md)

## Najczęściej zadawane pytania

:::details Główne cele x-cmd {open}
Wielu znajomych zna x-cmd dzięki możliwości pobierania setek narzędzi, ale to nie jest istota i główny cel x-cmd.

1. Dostarczyć małą i odporną bibliotekę posix-shell działającą w większości współczesnych środowisk posix-shell
2. Na bazie punktu 1 opracować lekkie opakowania tradycyjnych poleceń, poprawiające wrażenia użytkownika
3. Pozwolić użytkownikom jednym kliknięciem wdrożyć własne skrypty python/js lub skrypty kolegów z pracy, automatycznie rozwiązując problemy z pobieraniem i zależnościami

W punktach 2 i 3 napotkaliśmy odpowiednio na brakujące binaria wymagające instalacji. Rozwiązania przy starcie projektu, dwa lata temu:

1. Jeśli narzędzie da się obsłużyć skryptami shell i awk, próbowaliśmy pisać moduły, które je zastępują
2. Na początku udostępnialiśmy statycznie skompilowane binaria i planowaliśmy starannie wybrać 50 potężnych i reprezentatywnych binariów, tworząc specjalnie dla tego moduł static-build
3. W miarę jak liczba rosła, a static-build nie zaspokajał kolejnych potrzeb, dwa lata temu musieliśmy spróbować opracować moduł pkg
:::

:::details Zarządzanie pakietami w Windows — scoop, winget, choco {open}
- Działają wyłącznie w Windows
- x-cmd opakował odpowiadające im moduły i dodał podpowiadanie poleceń oraz interfejs TUI
:::

:::details Podsumowanie {open}
1. Celem x-cmd pkg jest zapewnienie oficjalnych źródeł i przeglądu bezpieczeństwa oraz przezroczyste udostępnianie instalacji oprogramowania w postaci binarnej (github, npm)
   - x-cmd pierwotnie nie chciało zajmować się zarządzaniem pakietami, ale ponieważ musi instalować narzędzia w minimalnym środowisku przy minimalnej ingerencji (zależy tylko od podstawowego środowiska poleceń posix), moduł pkg zaprojektowano z tym celem
   - x-cmd/pkg nigdy nie zamierzało zastępować żadnych istniejących narzędzi do zarządzania pakietami, tym bardziej systemowych menedżerów pakietów
   - x-cmd pkg obejmuje 500 programów; choć planuje je zwiększać, nie zamierza stać się uniwersalnym narzędziem do zarządzania pakietami — udostępnia wyłącznie pakiety pasujące do scenariuszy i potrzeb użytkowników x-cmd
   - Teraz pkg ma jeszcze jeden cel: dawać modułowi LLM w x-cmd więcej napędu z oprogramowania open source
2. Techniczna istota x-cmd to zestaw bibliotek shella, dlatego w formie `x <mod>` opakowuje i rozbudowuje istniejące narzędzia do zarządzania pakietami — dodając na przykład przegląd i interakcję z lokalnymi oraz zdalnymi informacjami o pakietach, korzystanie z otwartych źródeł inteligencji bezpieczeństwa (osv, kve, shodan) i narzędzi (osv-scanner, grype) do zapobiegania podatnościom, szybkie ustawianie proxy i przełączanie się między mirrorami:
   - Zarządzanie pakietami systemowymi: [apt](/pl/mod/apt.md), [yum](/pl/mod/yum.md), [dnf](/pl/mod/dnf.md), [pacman](/pl/mod/pacman.md) ...
   - Zarządzanie narzędziami programistycznymi: [asdf](/pl/mod/asdf.md)
   - Zarządzanie pakietami firm trzecich: [brew](/pl/mod/brew.md), [scoop](/pl/mod/scoop.md)
   - System wasm: [wasmer](/pl/pkg/wasmer.md), [wasmedge](/pl/pkg/wasmedge.md), [wasmtime](/pl/pkg/wasmtime.md) itd.
   - System [cosmo](/pl/mod/cosmo.md)
3. [install](/pl/install/.md):
   - Początkowo zebrał wszystkie oficjalne skrypty instalacyjne w formie `curl | sh`
   - Teraz planuje ujednolicić nazwy całego popularnego oprogramowania, które te narzędzia potrafią instalować, i włączyć je do modułu install
:::
