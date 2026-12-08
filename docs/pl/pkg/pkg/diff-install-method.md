---
url: /pl/pkg/diff-install-method.md
---

# x-cmd pkg

## Pierwotny zamysł x-cmd pkg

1. Szczerze mówiąc, nie chciałem tworzyć menedżera pakietów, bo to zbyt ciężkie zadanie. Jednak biorąc pod uwagę wrażenia użytkownika — mod musi działać płynnie na różnych powłokach posix, w różnych regionach, w lekkiej postaci — wymyślenie koła od nowa jest jedyną opcją.
2. Najważniejszym celem x-cmd pkg jest wspieranie modów — różnych potrzeb programistycznych, konserwacyjnych i testowych, reprezentowanych przez różne moduły x-cmd.
3. Na podstawie 1 i 2 pkg zawsze miało bardzo mały cel (z innej perspektywy — bardzo niezbyt chwalebny):
    - Początkowo planowano udostępnić tylko 20 najczęściej używanych pakietów, sądziliśmy też, że 100 w zupełności wystarczy.
    - Początkowo planowano udostępniać tylko pakiety mniejsze niż 1MB po kompresji xz, później limit podniesiono do 5MB, a z niechęcią przyjęto 30MB.
4. Jednak od początku do końca uważamy, że skoro jest to pakiet dostarczany przez x-cmd, musi być wysokiej jakości i spełniać następujące wymagania:
    - Wszystkie powinny obsługiwać jednocześnie Linux/Mac/Windows (później także FreeBSD/OpenBSD/NetBSD).
    - Udostępniać najnowszą wersję — nie przepuszczać najpotężniejszych funkcji; udostępniać kilka stabilnych wersji — by zaspokoić potrzeby możliwych dziwnych kombinacji, jakie mogą wystąpić w rzeczywistych instalacjach u klientów.
    - Przede wszystkim: bezpieczny, o przejrzystym kodzie źródłowym i niezawodny.
    - Utrzymujemy, że dla każdego pakietu napiszemy rekomendację i przygotujemy odpowiednie demonstracje — by obniżyć próg wejścia dla użytkowników nowych pakietów, by zaczęli z nich korzystać szybciej i by dobre rzeczy mogły się wykazać.
5. Jest ich teraz 536, a lista zadań wciąż jest spora:
    - Świat jest zbyt ciekawy, a nasi użytkownicy zbyt ciekawi — to trudna praca, ale warto ją wykonać, prawda?
    - Zasoby programistyczne x-cmd są jednak ograniczone. W poszczególnych ogniwach mogą więc zdarzać się problemy; jeśli na któryś trafisz, śmiało zgłoś [issue](https://github.com/x-cmd/x-cmd/issues) — zajmiemy się nim możliwie szybko.

## Czego system x-cmd pkg nie będzie robić

1. x-cmd/pkg nie będzie zgodny z wcześniejszymi plikami konfiguracyjnymi takimi jak `.nvmrc`:
    - Zasoby programistyczne są ograniczone.
    - Stwierdziliśmy, że asdf jest wspierany, więc zostawiamy to asdf — x-cmd udostępnia moduł asdf oraz metodę instalacji asdf jednym kliknięciem (x-cmd automatycznie rozwiąże zależność git asdf).
2. x-cmd/pkg nie stanie się menedżerem pakietów dla całego systemu:
    - Moim zdaniem najważniejszą i najbardziej pracochłonną częścią dystrybucji systemu operacyjnego jest system pakietów oprogramowania — w końcu użytkownicy potrzebują przede wszystkim wartości, jaką daje oprogramowanie.
    - Poważna dystrybucja systemu operacyjnego przeprowadza wiele testów systemu pakietów, a nawet bierze pod uwagę dostosowanie do sprzętu.
    - Wiele z tych rozważań wykracza poza możliwości x-cmd.
    - To nie jest rdzeń wartości x-cmd — x-cmd to po prostu lekki, zadowolony skryptowy elf, który pomaga użytkownikom wstrzyknąć moc skryptów w potrzebne im środowisko.
    - Dlatego od samego początku myślimy o tym, jak lepiej integrować się z menedżerami pakietów takimi jak apt/dnf/apk/brew/asdf/scoop/winget/choco i zapewnić pewne interakcje oraz opakowanie modułowe, by ich zachowanie było możliwie jednolite.
3. x-cmd/pkg nie stanie się menedżerem oprogramowania desktopowego:
    - Obciążenie pracą jest zbyt duże.
    - Poza systemowym menedżerem pakietów istnieją jeszcze flatpak/snap/appimage.

## Tak używamy tego jako pracowity programista, a zarazem zadowolony użytkownik

1. Zwykle używam `x jq`, `x yq`, `x tmux` bez namysłu; nigdy nie martwię się, czy dane oprogramowanie jest zainstalowane.
2. Jeśli chcesz utrzymywać projekt w node, możesz użyć `x nvm` albo `x asdf`.
3. Aby zainstalować często używane oprogramowanie, użyj `x install brew`, aby zainstalować brew, albo `x install docker`, albo `x install sdkman`.
4. W Debian/Ubuntu, jeśli trafisz na łańcuch narzędzi kompilacji lub oprogramowanie systemowe, użyj `x apt`, aby znaleźć odpowiednie oprogramowanie, i wybierz je jednym kliknięciem, aby potwierdzić instalację; tak samo jest w innych systemach (systemy RedHat albo Alpine).
5. Używaj `x scoop` lub `x asdf`, aby odkrywać nowe oprogramowanie.

## Zewnętrzne asdf oraz scoop/choco to dobry wybór

1. [asdf](/pl/mod/asdf.md) ma ogromną liczbę pakietów społeczności — policzyliśmy, blisko 900. To żywa społeczność; x-cmd pkg przyjmuje model, w którym użytkownicy zgłaszają zapotrzebowanie, x-cmd je przegląda i pisze opakowanie, a potem integruje, co jest dość zachowawcze i stąd naturalnie prowadzi do mniejszej liczby pakietów.
2. [scoop](/pl/mod/scoop.md) integruje różne pakiety oprogramowania w systemie Windows; co ważniejsze, większość oprogramowania ze scoop nie wymaga uprawnień do instalacji i używania.
3. [choco](/pl/mod/choco.md) to menedżer pakietów dla systemów Windows. To także pierwszy menedżer oprogramowania Windows, którego użyłem. Ma ogromną liczbę pakietów oprogramowania.

## Menedżerowie pakietów na poziomie systemu

1. [apt](/pl/mod/apt.md) to menedżer pakietów systemów Debian/Ubuntu.
2. [pacman](/pl/mod/pacman.md) to menedżer pakietów systemów Alpine.
3. [dnf](/pl/mod/dnf.md) to menedżer pakietów systemów Fedora.
4. [apk](/pl/mod/apk.md) to menedżer pakietów systemów Alpine.
5. [brew](/pl/mod/brew.md) to menedżer pakietów systemów Mac.
6. [winget](/pl/mod/winget.md) to menedżer pakietów systemów Windows.
