---
url: /pl/start/design-faq.md
---

# Filozofia projektu X-CMD i FAQ

**X-CMD** to wielofunkcyjny zestaw narzędzi wiersza poleceń oparty na **funkcjach biblioteki POSIX Shell**, dostarczający wielorazowo używalnej funkcjonalności podstawowej dla Basha / ZSH / ASH / DASH i innych shelli.

## Kluczowe pojęcia

::::ul
:::li Doświadczenie bez instalowania
Uruchamiaj narzędzia tak, jak otwierasz stronę internetową, bez wcześniejszego instalowania skomplikowanych zależności
:::
:::li Lekkość i przenośność
tar.gz to zaledwie 1,5MB, a cały pakiet tylko 3MB — mniej niż wiele plików graficznych
:::
:::li Bezpieczeństwo na pierwszym miejscu
- Kuratorowane oficjalne pakiety źródłowe, wtórna kompresja xz
- Obsługa piaskownicy (Docker Snap, sandbox-exec i inne)
:::
:::li Bez potrzeby uprawnień root
Instalacja na poziomie użytkownika, bez wpływu na środowisko systemowe
:::
::::

## System modułów

X-CMD porządkuje funkcjonalność w moduły — publicznie dostępnych jest **ponad 100 modułów**:

::::ul
:::li Biblioteka podstawowa POSIX Shell
Uniwersalne funkcje dla środowisk wieloshellowych
:::
:::li Ulepszanie poleceń natywnych
Opakowanie i wzbogacenie poleceń systemowych, takich jak [`x id`](/pl/mod/id.md), [`x uname`](/pl/mod/uname.md)
:::
:::li Zarządzanie narzędziami binarnymi
Automatyczne rozwiązywanie zależności przez [`env/pkg`](/pl/mod/env.md), bez potrzeby uprawnień root
:::
:::li Asystent instalacji oprogramowania
Moduł [`install`](/pl/mod/install.md) zbiera popularne metody instalowania programów
:::
:::li Menedżer motywów
Moduł [`theme`](/pl/mod/theme.md) zapewnia zarządzanie motywami w różnych shellach
:::
:::li Pozostałe ulepszenia
Rozszerzenia Dockera, narzędzia wywołujące AI i wiele więcej
:::
::::

📚 [Zobacz pełną listę modułów](/pl/mod/.md)

## Rozwiązywane problemy

::::ul
:::li Zarządzanie zależnościami i izolacja
Moduły przygotowują zależności na żądanie, bez wpływu na środowisko systemowe
:::
:::li Bezpieczne wykonywanie w piaskownicy
Zapewnia bezpieczeństwo przy uruchamianiu kodu wysokiego ryzyka
:::
:::li Obsługa bez uprawnień root
Instalowanie narzędzi w środowiskach bez dostępu root
:::
:::li Jednolity styl CLI
Struktura podpoleceń poprawia wygodę użycia
:::
:::li Lekka komunikacja z API chmurowymi
Upraszcza wywołania API między platformami
:::
:::li Akceleracja mirrorów i przezroczyste proxy
Optymalizuje doświadczenie pobierania oprogramowania w Chinach
:::
::::

## FAQ

### Czy X-CMD jest rozwijany wyłącznie w Shellu?

Nie. Rdzeń używa POSIX Shell + AWK, ale dobiera najlepsze rozwiązanie do wymagań. Na przykład moduł [`html`](/pl/mod/html.md) używa Denodo do złożonych zadań.

### Dlaczego POSIX Shell?

| Zaleta | Opis |
|-----------|-------------|
| Lekkość i wydajność | Niskie zużycie zasobów, działa w większej liczbie środowisk |
| Szybki start | Błyskawiczna reakcja |
| Łatwe wdrożenie | Mniej niż 3MB, bez skomplikowanej instalacji |
| Szeroka zgodność | Działa w shellach na Alpine, BSD i innych systemach |

Dla porównania: wczesne rozwiązanie POC w TypeScript zajmowało około 30MB po kompresji, a start trwał około 100ms.

Przez trzy lata dogłębnie badaliśmy, jak pisać stabilny i wydajny kod w różnych POSIX Shellach. Nawet w środowiskach pozbawionych `libcurse`, `tput`, `jq` czy `yq` potrafimy uzyskać wydajne interfejsy interaktywne i możliwości przetwarzania danych.

### Jak X-CMD wpisuje się w filozofię Unixa — jedno polecenie, jedno zadanie do końca?

Czasem ludzie widzą, że x-cmd skleja wiele prymitywnych poleceń, i zakładają, że łamie to filozofię Unixa. Wyjaśnię więc swoje myślenie.

**Robienie jednej rzecz dobrze jest świetne. Ale co jeśli moje zadanie wymaga kilku poleceń?**

Filozofia Unixa, o której się mówi, jest w istocie zasadą projektowania polegającą na podziale funkcjonalności między polecenia. To nie jest zasada rozwiązywania problemów i z pewnością nie jedyna.

Celem filozofii Unixa jest, aby każde polecenie schodziło głęboko we własnej dziedzinie, a następnie integrowało się przez potoki, pliki, IPC i tym podobne, by rozwiązywać zadania. Działa to dobrze od dziesięcioleci.

Wcielenie tej filozofii w życie wymaga mocnego węzła wiązania — bystrego, dobrze poinformowanego programisty sparowanego z językiem kleju — a to właśnie punkt, który pomija wielu purystów filozofii Unixa kwestionujących x-cmd.

**x-cmd jest przede wszystkim biblioteką shella; shell jest rodzimym językiem kleju systemu; a zadaniem biblioteki shella jest być dobrym klejem.**

Zrozumiałem to już w 2022 roku i od tamtej pory tak robię. Każdy moduł x-cmd w istocie robi dokładnie to jedno — skleja rozproszone narzędzia za pomocą shella, języka kleju, który dostarcza system.

**Poza klejeniem x-cmd i jego moduły są w istocie dalszym rozwinięciem filozofii Unixa.**

Zanim pójdziemy dalej, porozmawiajmy o tym, jak zdefiniować „jedną rzecz".

Z perspektywy implementacji dokumentów roff polecenie `man` jest messem — powinno tak naprawdę składać się z roff, find i vi. Ale jeśli spojrzymy na perspektywę potrzeb użytkownika, chce on po prostu przeczytać instrukcję. Użytkownik nie musi wiedzieć o roff (zakładam, że 99% użytkowników `man` nie ma pojęcia, czym jest składnia roff ani makra mom — sam dowiedziałem się, że format nazywa się roff, dopiero dlatego, że projekt shella w x-cmd trzyma się blisko natywnych konwencji, co zmusiło mnie do udoskonalenia wielu stron man).

Największą wartością filozofii Unixa jest więc, z perspektywy użytkownika i zadania, przeprojektowanie najprostszego modelu myślowego, który rozwiązuje podstawowy problem użytkownika. To taki model powinien wyglądać projekt narzędzia. Moduły x-cmd — oraz „supermoduły" budowane z modułów podstawowych — są projektowane z myślą o tym.

Oczywiście filozofia Unixa oferuje więcej. Po stronie inżynierskiej przynosi realne korzyści.

Weźmy na przykład moje binaria klienckie dla github, gitee i wikipedia. We wszystkich trzech wspólna jest obsługa protokołu sieciowego. Istnieje wiele sposobów obsługi tej części — na przykład dynamicznie ładowane biblioteki współdzielone. Ale przy shellu ta wspólna część to po prostu polecenie `curl`. Moduły `gh` (github), `gt` (gitee) i `wkp` (wikipedia) w x-cmd zawierają wyłącznie opakowania shella wokół tych API, trochę przetwarzania i lekką wizualizację. Dzięki temu ponad 300 modułów mieści się w 1,5MB. Typowy projekt w Go lub Rust, nawet sam tylko odpowiednik `wkp`, przekroczyłby już 3MB.

Tak więc x-cmd nie tylko rozumie filozofię Unixa w swoim projekcie — podnosi jej wartość inżynierską na dość wysoki poziom, a konkretną nagrodą jest upakowanie ponad 300 modułów w 1,5MB.

### Czy łamie zasady KISS?

KISS (Keep It Simple, Stupid) to istotna przesłanka, ale nie dogmat.

**Projekt przestrzeni nazw**:
- X-CMD zbiera polecenia w przestrzeni nazw `x`, podobnie jak `docker run`, `go run` czy `npx`
- Unika piętrzenia wszystkich funkcji w jednym miejscu
- Wcześniej próbowaliśmy mechanizmu `import` (wewnętrzne polecenie `xrc`), ale łatwo powodował konflikty i zaśmiecanie środowiska

**Rozmiar i wydajność instalacji**:
- `tar.gz` to zaledwie 1,5MB, cały pakiet 3MB
- Wczesne próby pobierania pojedynczego pliku na żądanie dawały słabe doświadczenie przy niestabilnych sieciach
- W przyszłości możemy przejść na `tar.xz`, by jeszcze zmniejszyć rozmiar

**Przejrzystość i zgodność kodu**:
- Używa polecenia `source` do ładowania kodu
- Korzysta wyłącznie z wybranego podzbioru funkcji POSIX Shell
- Zweryfikowano na różnych popularnych dystrybucjach

### Czy łamie zasadę "jedno polecenie robi jedną rzecz"?

`x` należy rozumieć jako **przestrzeń nazw**, a nie pojedyncze polecenie.

::::ul
:::li Analogia
- Shell w porównaniu z Pythonem
- System modułów X-CMD = biblioteka standardowa Pythona
- System `pkg` i `hub` ≈ `pip`
:::
:::li Unikanie konfliktów nazw
Wszystkie funkcje zbierają się w przestrzeni nazw `x`, co ogranicza konflikty z poleceniami systemowymi lub narzędziami firm trzecich
:::
:::li Zmniejszanie obciążenia poznawczego
Terminologia wprowadzana jest ostrożnie, zgodnie z istniejącymi konwencjami, na przykład modułu [`tldr`](/pl/mod/tldr.md)
:::
:::li Wolność i bezpieczeństwo rozszerzeń
Biorąc za przykład moduł `docker`:
- Zapewnia, że rozszerzone polecenia nie kolidują z użyciem poleceń natywnych
- Użytkownicy mogą swobodnie wybierać polecenia oficjalne albo `x docker`
- Wyprzedzający i staranny projekt unika potencjalnych konfliktów
:::
::::

### Za dużo funkcji do zapamiętania?

Nie trzeba zapamiętywać wszystkich poleceń:
- Skorzystaj z funkcji wyszukiwania w dokumentacji
- Skorzystaj z modułu [`tldr`](/pl/mod/tldr.md), aby szybko zobaczyć przykłady
- Odkrywaj polecenia za pomocą uzupełniania <kbd>Tab</kbd>
- Oglądaj filmy tutorialowe, aby zrozumieć zastosowania scenariuszowe

### Dla kogo jest X-CMD?

::::ul
:::li Deweloperzy
Deweloperzy lubiący używać wiersza poleceń, by zwiększać wydajność
:::
:::li Administratorzy systemów
Ci, którym potrzebna jest praca międzyplatformowa, bez uprawnień root
:::
:::li Integratorzy narzędzi
Użytkownicy chcący jednolitego zestawu narzędzi
:::
::::

### Jak trudne jest rozpoczęcie?

Praca w wierszu poleceń sama w sobie nie jest skomplikowana. X-CMD daje początkującym łagodniejszą krzywą uczenia dzięki opakowaniu w shellu.

### Obsługiwane systemy?

- **Linux** - wsparcie główne
- **macOS** - wsparcie główne
- **Windows** - obsługuje Git-Bash i WSL (zalecamy WSL)

### Czy istnieje wsparcie społeczności?

Tak, [grupy społeczności na GitHubie i WeChacie](/pl/start/community.md), zapraszamy do udziału.

> Nasze FAQ stale się poprawia. Wkład przez [GitHub Issues](https://github.com/x-cmd/x-cmd/issues) jest mile widziany.

### Czysty shell i awk — czy wydajność nie będzie słaba i czy nie zmarnujemy prądu?

Nie przeprowadziłem jeszcze rzetelnych benchmarków w tym zakresie — do tego jeszcze dojdę. Mogę jednak zarysować, dlaczego x-cmd w ogóle nie trafia na te problemy.

1. Większość tego, co x-cmd skleja, jest ograniczona przez I/O, często I/O sieciowe. W takich zadaniach dominuje oczekiwanie na sieć (200ms–2s); przetwarzanie napisów w shellu to najwyżej kilka ms.

2. Nawet w dziedzinach, w których błyszczy C i jego krewni, shell nie musi być wolniejszy.

   Każde zadanie uruchamiane jako proces shella płaci koszt fork/exec — zwykle 3–10ms. Atrybutne zadanie napisane w czystym shellu może jednak zakończyć się w mniej niż 1ms obliczeń. To nie jest shell bijący C — to brak kosztu startu przy każdym wywołaniu.

   Konkretny przykład: moduł `x date` napisany jest w czystym shellu. Nie wymyślamy koła od nowa; po prostu nie chcemy, by każdy wiersz logu w długim skrypcie płacił 3ms za wywołanie zewnętrznego `date`. `x date` zwraca rozdzielczość milisekundową w około 0,1ms — świetnie sprawdza się w skryptach uruchamiających wiele potoków.

3. **Co do pamięci** — sam proces shella jest maleńki (kilka MB), a x-cmd ładuje moduły przez `source` tylko na żądanie, więc jego footprint jest jeszcze mniejszy.

   Co ważniejsze, gdy proces shella kończy zadanie i się zamyka, dynamicznie załadowane biblioteki oraz zajmowana przez nie pamięć również są zwalniane. To fundamentalnie inny paradygmat niż długotrwałe aplikacje JS / Python / Go / Rust — te procesy często działają godzinami, a nawet dniami, a pamięć z czasem rośnie.

   Porównaj OpenClaw z `x claw`: `x claw` realizuje zadanie, składając krótkotrwałe procesy i polegając na tych samych stabilnych mechanizmach, które system operacyjny dopracowywał przez pół wieku — izolacja procesów, ładowanie na żądanie i zwalnianie pamięci przy zakończeniu procesu. Wzrost pamięci i kumulacja, które narastają w długotrwałych procesach takich jak OpenClaw — i wynikające z nich kaskadowe problemy z kompresją pamięci i presją na swap — są w `x claw` ominięte z samego projektu.

4. A co z obciążeniami CPU? Przyspieszamy je binariami. Dokładnie tu wchodzi kuratorowany system x pkg — zestaw pakietów bez potrzeby uprawnień root, który możesz traktować jak przygotowane przez nas binaria dla ekosystemu x-cmd.

5. Jeśli połączyć powyższe punkty: szybszy start, brak zbędnych forków procesów, najszybsza ścieżka dobierana do scenariusza i dokładniejsze zwalnianie pamięci — całościowo spada zużycie energii.

### Czy x-cmd zna tylko shell/awk?

Na przykład [moduł ajv](/pl/mod/ajv.md) używany do lintowania JSON / YAML to opakowanie biblioteki ajv przez Deno, z flagami uruchomienia sterowanymi z shella.

A potem mamy ponad 600 kuratorowanych i osobiście zweryfikowanych pakietów pkg, pełnych binariów stworzonych z myślą o wydajności — ekosystem x-cmd może ściągnąć je na żądanie, w sposób bezpieczny.

### Nie chcę, by binaria instalowały się automatycznie — czy mogę wyłączyć x pkg?

1. Najpierw jedno doprecyzowanie: x-cmd nie wykonuje w istocie „instalacji na poziomie systemu". To, co rozumiemy przez „pobieranie na żądanie", to po prostu ściągnięcie pakietów x pkg do `~/.x-cmd/pkg/` na czas bieżącej sesji — środowisko systemowe pozostaje nietknięte.

   Jeśli nawet takie „pobieranie do katalogu użytkownika i używanie w bieżącej sesji" jest za dużo, można to wyłączyć w konfiguracji — w pełni rozumiemy motywację bezpieczeństwa. Po wyłączeniu x-cmd nie pobierze niczego sam; dopiero gdy uruchomisz moduł wymagający konkretnego binarium, x-cmd bezpiecznie się zakończy i dokładnie wskaże, które binarium zainstalować, aby kontynuować.

2. x pkg to nie brew i nie apt. Bez stanu globalnego, bez daemona; to, co pobierane jest automatycznie, zawsze pochodzi z naszego osobiście kuratorowanego zestawu x pkg, nigdy z losowego projektu open source. Każde działanie jest możliwe do sprawdzenia, a odinstalowanie to po prostu „usuń katalog". To również powód, dla którego ściśle kontrolujemy łączną liczbę pakietów x pkg — każde włączenie oceniamy i weryfikujemy osobiście.

3. Bezpieczeństwo x pkg jest współstrażone przez społeczność — publikujemy każdą decyzję o przyjęciu (wybór / weryfikacja / akceptacja / monitorowanie), a użytkownicy mogą zgłaszać nowych kandydatów albo podważać uzasadnienie istniejących. To przeciwieństwo modelu npm „wypuść, potem oceń".

### Czy dodałeś x pkg, bo lubisz wymyślać koło od nowa?

Nie, wręcz przeciwnie. Od 2022 do 2023 obserwowałem tę przestrzeń w poszukiwaniu lepszej alternatywy. Zanim powstał x pkg, pakiety x-cmd były kompilacjami statycznymi — podobnie jak osobiste skrzynki narzędziowe, które wielu administratorów kompletuje samodzielnie.

Uważałem, że x-cmd potrzebuje lekkiego menedżera pakietów. Jego cel: gdy skrypt trafi na funkcję, której nie ma, nie powinien się zatrzymywać i żądać instalacji, ani wymagać wcześniejszej instalacji wszystkich zależności (nawet jeśli użytkownik wykorzysta z nich tylko część). Uważamy, że najlepszym rozwiązaniem jest pobieranie na żądanie.

Poza tym w porównaniu z klasycznymi menedżerami pakietów x pkg przyjmuje nieco inne stanowisko w kwestii pakowania. Stawiamy na kompilacje statyczne i jak najmniej zależności. Oczywiście przy dużych pakietach wspólnych nadal rozdzielamy części — jeśli pakiet wymaga Pythona, wydzielamy pakiet funkcji od pakietu standardowej biblioteki Pythona i pobieramy każdy na żądanie. Nie chcę jednak rozbijać pkg na drobne kawałki wyłącznie dla precyzyjności, ciągnąc za sobą cały bałagan zarządzania zależnościami na poziomie łatek. To kwestia stopnia. Na szczęście wraz z rozwojem Rusta i Go kompilacje statyczne stały się niejako domyślne dla nowych aplikacji CLI.

Najbardziej żałuję, że pixi odkryłem dopiero około połowy 2024 roku. Niektóre z jego decyzji projektowych i wydajnościowych różnią się od moich, ale gdybym znał pixi przed zaimplementowaniem x pkg, z dużym prawdopodobieństwem wykorzystałbym je bezpośrednio i umieścił potrzebne mi pakiety na conda-forge.

## Jaki jest mechanizm piaskownicy x-cmd?

Obecnie rozważam wprowadzenie domyślnej piaskownicy dla pkg. Nie wdrożyłem jej jednak z kilku powodów:

- kuratorowanie pkg samo w sobie daje jedną warstwę ochrony;
- piaskownica dodaje narzut na start, co nie służy ścieżkom wrażliwym na czas uruchomienia;
- piaskownicowanie zewnętrznego pkg wymaga pełnego rozpoznania wszystkich jego przypadków brzegowych — w przeciwnym razie przynosi niepotrzebne kłopoty użytkownikom i społeczności deweloperskiej tego pakietu.

**Obecnie:**
Część skryptów JS już działa w piaskownicach Denodo, w tym ajv do lintowania JSON i YAML oraz niektóre pomocniki Playwright do konwersji HTML na Markdown. Znamy dokładnie granice tych funkcji, więc odpowiednio ograniczamy uprawnienia. Nawet jeśli kiedyś pakiet upstream zawiesi podatność, kontrola uprawnień piaskownicy potrafi skutecznie stłumić jej wykorzystanie (na przykład: brak nieautoryzowanego IO na plikach, brak tworzenia nowych procesów).

**W przyszłości:**
Dla długotrwałych ścieżek, gdzie start nie jest kluczowy, wprowadzimy natywne mechanizmy piaskownic macOS i Linux.

Już w 2025 roku wykonaliśmy sporo pracy projektowej i prototypowej w module `sb`. Wśród nich `x mac sb` to jeden z najbardziej dojrzałych wrapperów `sandbox-exec` na macOS. Warto czekać na ciąg dalszy.

## Dlaczego wspierać Windows?

W pewnym momencie w środowisku open source zadomowiło się przekonanie: „Windows nie nadaje się do tego", więc projekty odmawiają wsparcia dla Windowsa (nawet gdy wsparcie to czasem wymaga poważnego wysiłku inżynierskiego).

Rozumiem, jak w ciągu ostatnich dwudziestu lat część użytkowników skierowała swój sprzeciw wobec Microsoftu w odrzucenie ekosystemu Windowsa.

Moje stanowisko jest takie: użytkownicy Windowsa i Microsoft to dwie różne rzeczy, które należy rozpatrywać osobno. Oczywiście, jeśli taką decyzję podejmie twoja społeczność, szanujemy ją.

Powiem tylko tyle o wizji x-cmd: chcę, żeby każdy mógł używać jednego zestawu prymityw poleceń na Windowsie, Linuksie i macOS i swobodnie czerpać z ekosystemu POSIX / GNU. A jako jeden z użytkowników x-cmd chętnie odpalam czasem swój gamingowy rig z Windowsa i między sesjami gier uruchamiam `x claw` z Git-Basha, z takimi samymi nawykami jak na macOS i Linuksie — żeby porozmawiać ze swoim agentem i z GitHubem.

Tak więc głęboko szanuję pracę msys2 i mingw — nawet choć moduły x-cmd napotykały mnóstwo przeszkód podczas prac nad zgodnością, to gdy odwrócę perspektywę, widzę, ile wysiłku inżynierskiego msys2 i mingw włożyły w przeniesienie POSIX na system zaprojektowany zupełnie inaczej.
