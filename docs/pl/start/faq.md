---
url: /pl/start/faq.md
---

# Najczęściej zadawane pytania o X-CMD

## Q0: Dlaczego [1min](/pl/1min/.md) używa shella zamiast języków wyższego poziomu

Zaimplementowałem podobne rozwiązania w TypeScript, Go, Rust i C, zanim postanowiłem zbadać shella i AWK. Główne przesłanki były następujące:

::::ul
:::li Powszechna dostępność
Shell i AWK są obecne na większości systemów serwerowych i nie wymagają dodatkowego środowiska uruchomieniowego przy pobieraniu
:::

:::li Silna zdolność spajania
Shell ma doskonałe możliwości interakcji z systemem, co sprzyja opakowywaniu i rozszerzaniu
:::

:::li Szybkie uruchamianie
Czas uruchamiania shella jest bardzo krótki, co minimalizuje narzut wnoszony przez opakowywanie
:::
::::

W ciągu ostatnich trzech lat było wiele szczegółowych rozważań. Na przykład POSIX Shell i AWK mają wiele ograniczeń i problemów z wydajnością wykonania; po drodze podejmowano pewne kompromisy i schodzono na manowce. Szczegóły ewolucji technicznej opiszę w osobnym artykule później.

## Q1: Konflikty i nadpisywanie z podobnym oprogramowaniem

> **Pytanie oryginalne**: konfiguruję w .zshrc motyw ohmyzsh + starship wraz z niektórymi wtyczkami i wieloma ustawieniami. Czy x-cmd będzie miał pierwszeństwo przed moimi?

x-cmd jest zaprojektowany tak, aby możliwie unikać typowych konfliktów zmiennych i funkcji.

Weźmy przykład nvm:
- Po zainstalowaniu nvm, a następnie x-cmd, nvm nadal działa
- Jeśli dodatkowo używasz x-cmd env do instalacji node, to która wersja zostanie użyta, zależy od kolejności ładowania w bashrc/zshrc — **późniejsza nadpisuje wcześniejszą**

Podobnie, jeśli używasz zarówno motywów ohmyzsh, jak i motywów x-cmd, późniejszy nadpisze wcześniejszy. Wyłączenie motywów x-cmd zwykle nie wpływa na motywy ohmyzsh. Jeśli znajdziesz jakiekolwiek błędy, zgłoś je na [GitHub Issues](https://github.com/x-cmd/x-cmd/issues).

## Q2: Wpływ x-cmd na środowisko

::::ul
:::li Filozofia projektu
Lekki, szybki, przejrzysty i mało inwazyjny
:::

:::li Sposób ładowania
Dodaje tylko jeden wiersz kodu ładującego do bashrc/zshrc, opatrzony specjalnym komentarzem x-cmd, który można w każdej chwili ręcznie zakomentować, jeśli nie chcesz go ładować
:::

:::li Lokalizacja danych
Wszystkie pamięci podręczne, pakiety i katalogi instalacji znajdują się w `$HOME/.x-cmd.root`
:::
::::

Wyobrażam sobie x-cmd jako AK47: prosty projekt, wysoka niezawodność, potężna siła ognia, **zdolny do pracy w trudnych warunkach** (działa na ashowi z alpine, dashu z debiana, z zachowaniem spójnych doświadczeń użytkownika).

**Różnica polega na tym, że x-cmd ma również zdolność przywoływania**: pkg wprowadza oprogramowanie binarne i inne ekosystemy języków skryptowych, a oparty na curl klient WWW łatwo wywołuje usługi chmurowe i AI.

## Q3: Wpływ x-cmd na czas uruchamiania shella

**x-cmd wprowadził spore optymalizacje przy uruchamianiu**:

::::ul
:::li Czas ładowania
Na przykładzie MacBooka M1:
- ładowanie basha trwa około 50ms
- ładowanie zsh trwa około 120ms (z czego połowa przypada na ładowanie bash-completion/zsh-completion)
:::

:::li Przyszła optymalizacja
Te dwa frameworki zostaną całkowicie zastąpione frameworkiem advise w x-cmd, z celem projektowym poniżej 50ms
:::

:::li Ekstremalna wydajność
Gdy x-cmd jest wprowadzany jako biblioteka shella, ładowanie trwa około 13ms na MacBooku M1. Planujemy przeznaczyć kolejne 10ms na ładowanie advise, aby zamknąć ładowanie w 25ms
:::
::::

Robi już więcej niż wiele frameworków (asdf/nvm/pyenv + oh-my-zsh), ale przy krótszym czasie ładowania.

## Q4: Czy x-cmd można dostosować i rozszerzać

Tak, i to jest najważniejszy cel.

### Dla użytkowników shella

1. Wystarczy zdefiniować funkcję `___x_cmd_<name>`, a potem możesz jej używać przez `x <name>`
2. Jest wiele obszarów do dalszego rozwoju: szybkie własne podpowiedzi (związane z dopracowaniem modułu advise), prompty AI (standaryzacja interfejsu), generowanie pomocy
3. Lepsze specyfikacje pojawią się później

### Dla użytkowników Pythona/Node/Perla/Rubiego

1. Jako zespół profesjonalnie rozwijający POSIX Shell, nie zalecamy pisania aplikacji w POSIX Shell — jest zbyt wiele kwestii zgodności do uwzględnienia
2. Przez większość czasu używaj do rozwoju python/node/perl/ruby; te języki mają znormalizowane, uniwersalne narzędzia do zarządzania pakietami. Problem wdrożenia rozwiązują x-cmd pkg i mod
3. Po napisaniu skryptu, w dowolnym środowisku z zainstalowanym x-cmd, wystarczy uruchomić `x <script path>`, a x-cmd automatycznie rozwiąże zależności i wykona skrypt

## Q5: Synchronizacja i eksport konfiguracji

> **Pytanie oryginalne**: czy dla modułów theme i env istnieje funkcja synchronizacji/migracji/eksportu konfiguracji? Konfiguracja wieloplatformowa

Moduł hub i usługa hub zostaną wkrótce wydane, aby rozwiązać ten problem, zajmując się wysyłaniem i pobieraniem plików konfiguracyjnych. Ostrożność nie wynika z problemów z wdrożeniem funkcji, lecz z konieczności uwzględnienia prywatności oraz ochrony ważnych danych przez szyfrowanie i zabezpieczenia.

Czuję ciężar oczekiwań, ale potrzebuję czasu, żeby działać ostrożnie — nie chcę wprowadzając funkcje tworzyć problemów ze zgodnością.

## Q6: [pkg](/pl/pkg/.md), [mod](/pl/mod/.md) i rozwój funkcji

> **Pytanie oryginalne**: aplikacje narzędziowe zostały wzbogacone, ale czy użytkownicy, którzy chcą działać „z pudełka" / przy mniejszej konfiguracji, częściej sięgają po devutils, czy bardziej wizualne aplikacje?

::::ul
:::li Współistnienie
x-cmd nie wyklucza żadnych istniejących narzędzi i dąży do harmonijnego współistnienia z nimi nawet przy nakładaniu się funkcjonalności
:::

:::li Scenariusze ogólne
Cele projektowe są ukierunkowane na scenariusze ogólne — narzędzia mają działać zarówno w lokalnych środowiskach deweloperskich, jak i w rękach administratorów na nieznanych serwerach — przy minimalnej inwazyjności
:::

:::li Projekt interfejsu
Dążymy do prostych, ale wydajnych komponentów, oferując rozwiązania w różnych obszarach zgodnie z tymi samymi wzorcami interakcji. Operacje, nazewnictwo i interakcje gh, gt i gl są utrzymywane możliwie spójne
:::

:::li Adresowanie do użytkowników profesjonalnych
Projekt jest ostatecznie adresowany do użytkowników profesjonalnych. Użytkownicy początkujący to stan tymczasowy; osoby korzystające często w końcu staną się profesjonalistami. Wiele wysiłków włożono w przyjazność dla początkujących, dzięki czemu wiele poleceń działa od razu po instalacji
:::

:::li Brzytwa Ockhama
Nie mnożymy bytów ponad potrzebę. Nie wprowadzamy pośrednich pojęć tylko po to, by obniżyć krzywą uczenia; takie nadmiarowe pojęcia zwiększają złożoność, gdy użytkownicy osiągają poziom profesjonalny. Pozwólmy użytkownikom szybciej zacząnąć dzięki demonstracjom, tldr, konkretnym przykładom i scenariuszom
:::
::::

Pojawienie się AI przekonuje mnie, że utrzymywanie profesjonalnej precyzji i prostoty jest właściwe — samo AI może zapewnić użytkownikom wystarczające wskazówki.

## Q7: [Wymagania konfiguracji skrótów](/pl/mod/.md)

1. Użytkownicy mogą wywołać instalację fzf przez x-cmd poleceniem `x fzf`, albo zainstalować fzf własnymi metodami i używać go zgodnie z zaleceniami na oficjalnej stronie
2. Celem x-cmd jest dać użytkownikom wygodniejsze możliwości, minimalizując jednocześnie pozostałe koszty tych możliwości
