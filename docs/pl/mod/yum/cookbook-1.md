---
url: /pl/mod/yum/cookbook-1.md
---

<Terminal demo="/mod/yum.en.json" size="large" />

# x yum - Rozszerzone polecenie yum

`yum` to powszechnie używany menedżer pakietów w dystrybucjach Linuksa takich jak CentOS, Fedora i RHEL. Moduł `yum` z `x-cmd` rozszerza natywne polecenie `yum` o wygodniejszy interaktywny interfejs, przełączanie źródeł mirror, konfigurację proxy i inne funkcje, dzięki którym zarządzanie pakietami staje się wygodniejsze i wydajniejsze. Niezależnie od tego, czy dopiero zaczynasz z Linuksem, czy jesteś doświadczonym administratorem systemu, `x yum` pozwala zrobić więcej mniejszym nakładem pracy.

## Kluczowe możliwości

::::ul
:::li Interaktywna instalacja pakietów (x yum)
Pożegnij się z żmudnym wpisywaniem poleceń! x yum udostępnia intuicyjną listę interaktywną, w której z łatwością przeglądasz i wyszukujesz dostępne pakiety. Po wybraniu pakietu możesz zdecydować, czy go zainstalować (install), zainstalować ponownie (reinstall), wyświetlić informacje (info), czy przejrzeć repozytorium pakietów. To interaktywne podejście znacząco obniża próg wejścia dla nowych użytkowników, a jednocześnie zwiększa wydajność pracy zaawansowanych użytkowników
:::

:::li Szybkie przełączanie źródeł mirror (x yum mirror)
x yum mirror pozwala łatwo przejść na krajowe źródła mirror (takie jak Alibaba Cloud, USTC, Tsinghua University itd.), co istotnie przyspiesza pobieranie pakietów
- `x yum mirror ls`: wypisz wszystkie dostępne źródła mirror, z wyraźnie widocznymi nazwami, adresami URL i kodami
- `x yum mirror current`: wyświetl aktualnie używane źródło mirror, aby zobaczyć bieżącą konfigurację
- `x yum mirror set <mirror-code>`: przełącz się na wskazane źródło mirror (np. x yum mirror set ali)
- `x yum mirror unset`: przywróć oficjalne źródło domyślne, aby w razie potrzeby wrócić do pierwotnych ustawień
:::

:::li Elastyczna konfiguracja proxy (x yum proxy)
x yum proxy ułatwia zarządzanie ustawieniami proxy yum, niezależnie od tego, czy jesteś w firmowej sieci wewnętrznej, czy musisz sięgać do zasobów zewnętrznych przez proxy
- `x yum proxy use <proxy-address>`: ustaw globalne proxy, aby kierować wszystkie operacje yum przez wskazany proxy
- `x yum proxy unuse`: usuń konfigurację globalnego proxy i przywróć połączenie bezpośrednie
- `x yum proxy try <proxy-address>`: ustaw tymczasowe proxy, ważne tylko w bieżącej sesji shella, wygodne przy testach lub doraźnych potrzebach
- `x yum proxy untry`: anuluj tymczasowe proxy i wróć do poprzedniej konfiguracji sieci
- `x yum proxy run <command>`: uruchom wskazane polecenia w środowisku z proxy, aby wykonały się poprawnie przez proxy
:::

:::li Bezproblemowa integracja z natywnymi poleceniami yum
x yum jest w pełni zgodne ze wszystkimi natywnymi poleceniami i opcjami yum, więc nie musisz zmieniać swoich przyzwyczajeń. W przypadku poleceń wymagających uprawnień root (takich jak install, remove itd.) x yum automatycznie używa sudo — musisz tylko podać hasło, bez ręcznej zmiany użytkownika i bez dopisywania sudo na początku polecenia
:::
::::

## Instalacja i konfiguracja

Aby korzystać z modułu yum w x-cmd, musisz najpierw zainstalować x-cmd. Instrukcje instalacji znajdziesz w oficjalnej dokumentacji x-cmd. Po instalacji `x yum` jest gotowe do użycia bez dodatkowej konfiguracji.

## Przykłady użycia

1. **Interaktywna instalacja pakietów**:

    ```bash
    x yum
    ```

    Otwiera to interaktywną listę. Strzałkami przeglądasz, wpisujesz słowa kluczowe, aby wyszukiwać, a Enterem wybierasz pakiet. Następnie możesz zdecydować o instalacji, reinstalacji, wyświetleniu informacji i nie tylko.

2. **Przełączenie na mirror Alibaba Cloud**:

    ```bash
    x yum mirror set ali
    ```

    Przełącza źródło mirror yum na Alibaba Cloud, przyspieszając pobieranie pakietów.

3. **Wyświetlenie bieżącego źródła mirror**:

    ```bash
    x yum mirror current
    ```
    Pokazuje konkretną konfigurację źródła mirror, której używa teraz yum.

4. **Ustawienie globalnego proxy**:

    ```bash
    x yum proxy use http://127.0.0.1:8234
    ```

    Kieruje cały ruch yum przez proxy http://127.0.0.1:8234.

5. **Instalacja pakietu curl**:

    ```bash
    x yum install curl
    ```

    Działa tak samo jak natywne sudo yum install curl, ale jest bardziej zwięzłe.

6. **Wyświetlenie informacji pomocy yum**:

    ```bash
    x yum --help
    ```
    lub
    ```bash
    x yum -h
    ```

## Najczęściej zadawane pytania

::::ul
:::li Dlaczego niektóre polecenia wymagają podania hasła?
Ponieważ niektóre operacje yum (takie jak instalowanie lub usuwanie pakietów) wymagają uprawnień root. x yum używa wewnętrznie sudo do wykonania tych poleceń, więc musisz podać swoje hasło
:::

:::li Jakie dystrybucje obsługuje x yum mirror?
Obecnie x yum mirror obsługuje przede wszystkim CentOS, Fedora i RHEL. W przyszłości planowane jest wsparcie dla kolejnych dystrybucji
:::

:::li Jak zaktualizować x-cmd i moduł yum?
x-cmd zwykle ma własny mechanizm aktualizacji. Instrukcje aktualizacji znajdziesz w dokumentacji x-cmd
:::
::::

## Podsumowanie

Moduł yum w x-cmd znacząco poprawia wygodę i użyteczność yum, udostępniając interaktywny interfejs, przełączanie źródeł mirror, konfigurację proxy i inne funkcje. Niezależnie od tego, czy dopiero zaczynasz z Linuksem, czy jesteś doświadczonym administratorem systemu, `x yum` sprawia, że zarządzanie pakietami jest łatwiejsze i wydajniejsze. Ten przewodnik powinien pomóc Ci szybko zacząć z x yum i cieszyć się lepszym doświadczeniem pracy w wierszu poleceń!
