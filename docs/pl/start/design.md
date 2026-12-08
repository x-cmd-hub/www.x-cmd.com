---
url: /pl/start/design.md
---

# Przegląd projektu X-CMD

X-CMD to modularny zestaw narzędzi wiersza poleceń rozwijany w **POSIX Shell** i **AWK**, zoptymalizowany pod wymagania ery chmury.
Zawiera [menedżera pakietów](/pl/pkg/.md), który nie wymaga uprawnień root i umożliwia pobieranie na żądanie oraz integrację otwartoźródłowych narzędzi binarnych, rozszerzając funkcjonalność i poprawiając wydajność.

Cel projektu X-CMD: **ulepszać możliwości wiersza poleceń, a nie całkowicie zastępować istniejące narzędzia**, osiągając rozszerzalność dzięki elastycznej modularności.


## Ulepszanie funkcjonalności podstawowej


::::ul
:::li Ulepszone klasyczne polecenia
Opakowane rozszerzenia popularnych poleceń POSIX:
- [`x uname`](/pl/mod/uname.md) — upiększone wyjście dla czytelności
- [`x cd`](/pl/mod/cd.md) — [moduł cd](/pl/mod/cd.md), ulepszone przechodzenie między katalogami z obsługą szybkich skoków
:::
:::li Pobieranie narzędzi na żądanie
Wbudowany menedżer pakietów obejmuje popularne scenariusze:
- [`x jq`](/pl/mod/jq.md) — interaktywne przetwarzanie JSON połączone z [fzf](/pl/pkg/fzf.md)
:::
:::li Dostęp do usług chmurowych i AI
Dostęp do usług chmurowych zrealizowany przez opakowanie `curl`:
- [`x gh`](/pl/mod/gh.md) — [moduł gh](/pl/mod/gh.md), zarządzanie GitHubem z przyjaznym UI
- [`x gl`](/pl/mod/gl.md), [`x gt`](/pl/mod/gt.md), [`x cb`](/pl/mod/cb.md) — [moduł gl](/pl/mod/gl.md), [moduł gt](/pl/mod/gt.md), [moduł cb](/pl/mod/cb.md) dla GitLaba, Gitee i Codeberga
- [`x tldr`](/pl/mod/tldr.md) — [moduł tldr](/pl/mod/tldr.md), szybkie zapytania o przykłady poleceń
- [`x openai`](/pl/mod/openai.md), [`x gemini`](/pl/mod/gemini.md) — [moduł openai](/pl/mod/openai.md), [moduł gemini](/pl/mod/gemini.md) dla dostępu do LLM
:::
::::


## Studium przypadku: moduł tping

[Moduł tping](/pl/mod/tping.md) to typowy przykład filozofii projektu X-CMD.

### Struktura modułu
`tping` składa się z trzech części:
1. **Zbieranie danych (run)**: używa `curl`, aby pobrać dane połączenia Telnet, obsługuje błędy i wspiera pobieranie alternatywne.
2. **Przetwarzanie danych (parse)**: używa AWK do przetwarzania danych, ujednolicenia formatów i zapewnienia zgodności międzyplatformowej.
3. **Wizualizacja danych (vis)**: obsługuje CSV, TSV, JSON, mapy ciepła, wykresy słupkowe i inne formaty do analizy przez użytkownika.

Szczegółowa implementacja: [kod źródłowy tping](https://github.com/x-cmd/x-cmd/tree/main/mod/tping).

### Czy POSIX SHELL jest nieefektywny? Dlaczego shell/awk? Dlaczego nie rozwijać w Rust/Go?

Wiele osób pyta o wydajność shell/awk, ale w narzędziach takich jak `tping` wąskim gardłem jest głównie szybkość nawiązywania połączeń sieciowych, a nie przetwarzanie danych. Wolumen danych przetwarzanych przez awk jest zwykle mały, a narzut wydajnościowy jest na współczesnych komputerach znikomy.

W porównaniu z językami kompilowanymi shell/awk ma inne zalety:

- Pliki binarne są ograniczone architekturą zestawu instrukcji i zależnościami systemowymi, więc wymagają dystrybucji dla różnych systemów, zestawów instrukcji i bibliotek zależności, podczas gdy kod shell/awk działa niemal wszędzie.
- Na docelowych platformach wdrożeniowych kod tekstowy jest bardziej przejrzysty niż pliki wykonywalne, co ułatwia zrozumienie go użytkownikom, łatwiejsze wykrywanie ingerencji i łatwiejsze zmienianie parametrów, a nawet zachowania na bieżąco przez modyfikowanie kodu.

#### Dlaczego nie używać JS/TS/Pythona i innych języków skryptowych

- **Niski odsetek instalacji z wyprzedzeniem:** shell/awk zwykle jest dostępny wraz z systemem operacyjnym, a JavaScript/TypeScript/Python wymagają dodatkowej instalacji.
- **Długi czas startu:** środowiska uruchomieniowe tych trzech startują wolniej niż shell/awk, co może stać się wąskim gardłem w scenariuszach wymagających szybkiej reakcji.
- **Problemy ze zgodnością:** środowiska uruchomieniowe Pythona i JavaScriptu działają słabo na Linuksie opartym na musl.
- **Wydajność przetwarzania tekstu:** awk jest bardzo wydajny w przetwarzaniu tekstu.


## Strategia wielojęzyczna

Rdzeń X-CMD to Shell/AWK, ale nie ogranicza się on do tego.
Dla różnych scenariuszy X-CMD wybiera najodpowiedniejszy język implementacji:
- Narzędzia binarne: pobierane przez [pkg](/pl/pkg/.md) i uruchamiane z jego pomocą.
- Scenariusze złożone: czyszczenie HTML wykorzystuje Deno (TypeScript), aby zapewnić poprawność i wydajność.
- Rozwój modułów: łączy Shell/AWK z innymi językami, równoważąc wydajność i utrzymywalność.

### Przykład
`x html clean` używa Denodo, ponieważ:
- Przetwarzanie wyrażeniami regularnymi ma swoje ograniczenia.
- Wolumen danych HTML jest duży i wymaga wydajnego przetwarzania.
- Deno zapewnia lepsze bezpieczeństwo środowiska uruchomieniowego.


## X-CMD jako biblioteka narzędzi shella: brakujące możliwości dla nowoczesnych skryptów SHELL

X-CMD jest również nowoczesną biblioteką narzędzi shella, która zapewnia:
- możliwości parsowania JSON/YAML.
- komponenty interfejsu terminala.
- spójny interfejs wywoływania poleceń.

> Uwaga: przed wersją 1.0 stabilność interfejsu nie jest gwarantowana. Zalecamy skupienie się na korzystaniu z modułów, a nie na bezpośredniej zależności od interfejsu biblioteki.


## Zasady projektu

Projekt modułów X-CMD opiera się na trzech zasadach:

::::ul
:::li Zorientowany na UI
Ulepszone doświadczenie interakcji z poleceniami, na przykład [`ps`](/pl/mod/ps.md), [`docker`](/pl/mod/docker.md)
:::
:::li Zorientowany na AI
Zintegrowany LLM zapewniający inteligentną interakcję, zobacz [AI-LLM](/pl/start/ai-llm.md)
:::
:::li Ciągłe poszukiwania
Nieustanne optymalizowanie poleceń i modułów
:::
::::


## Komponenty podstawowe

### Lekki menedżer pakietów [pkg](/pl/pkg/.md)
Obsługuje instalowanie:
- Popularnych narzędzi CLI (jq, busybox, ffmpeg i inne)
- Nowoczesnych CLI (yq, exa, bat i inne)
- Różnych środowisk uruchomieniowych (python, node, java i inne)
- Różnych aplikacji i narzędzi

Zebrano około 570 narzędzi, które są stale aktualizowane. Biorąc pod uwagę środowisko sieciowe w Chinach, wszystkie zasoby są hostowane zarówno w regionie chińskim, jak i międzynarodowym, aby zapewnić spójne doświadczenie użytkownika.

### Usługi chmurowe i CLI AI

::::ul
:::li CLI platform gitowych
- [`gh`](/pl/mod/gh.md) — GitHub CLI, mniejszy i potężniejszy niż oficjalna wersja w Go
- [`gt`](/pl/mod/gt.md) — obsługa Gitee
- [`gl`](/pl/mod/gl.md), [`cb`](/pl/mod/cb.md) — GitLab, Codeberg (ukończone, w oczekiwaniu na wydanie testowe)
:::
:::li Moduły AI
- [`openai`](/pl/mod/openai.md), [`gemini`](/pl/mod/gemini.md) — dostęp do LLM
- [`txt`](/pl/mod/txt.md), [`tran`](/pl/mod/tran.md), [`co`](/pl/mod/co.md) — integracja z procesami wiersza poleceń
:::
:::li CLI publicznych API chmurowych
W trakcie prac, przed wydaniem wymaga obszernych testów
:::
::::


### Ulepszenia popularnych poleceń

- [`x git`](/pl/mod/git.md), [`x githook`](/pl/mod/githook.md), [`x gitconfig`](/pl/mod/gitconfig.md)
- [`x cd`](/pl/mod/cd.md) — [moduł cd](/pl/mod/cd.md), podobny do `autojump` i `z`, ale napisany w shell/awk

### Pozostałe moduły

- [`x theme`](/pl/mod/theme.md) — [moduł theme](/pl/mod/theme.md), lekki menedżer motywów obsługujący bash/dash/ash/zsh
- [`x hub`](/pl/mod/hub.md) — [moduł hub](/pl/mod/hub.md), platforma publikowania i wdrażania skryptów (już wkrótce)
- [`x ws`](/pl/mod/ws.md) — [moduł ws](/pl/mod/ws.md), narzędzie do zarządzania środowiskiem projektu łączące [env](/pl/mod/env.md) i [pkg](/pl/pkg/.md)


## Ulepszanie, nie zastępowanie: współpraca z poleceniami natywnymi

Moduły X-CMD nie są projektowane tak, by całkowicie zastępować polecenia natywne, lecz by je ulepszać i uzupełniać. X-CMD koncentruje się na poprawie doświadczenia najczęściej używanych funkcji poprzez elastyczne mechanizmy rozszerzeń, zapewniając wygodniejszą interakcję i potężniejszą funkcjonalność.

x-cmd nie próbuje całkowicie zastępować poleceń natywnych z następujących powodów:

- **Niepełne pokrycie funkcji:** każda aktualizacja poleceń natywnych może wprowadzać niezgodności. Choć x-cmd aktualizuje się częściej, nie obejmuje (i nie musi) wszystkich funkcji poleceń natywnych. x-cmd skupia się na poprawie doświadczenia najczęściej używanych funkcji (około 20%), a nie na dążeniu do pełnej repliki funkcjonalnej.
- **Brak możliwości pełnego zastąpienia stabilności poleceń natywnych:** natywne polecenia instalowane na poziomie systemu zwykle priorytetują stabilność. x-cmd stawia bardziej na wygodniejszą interakcję i lepsze doświadczenie użytkownika, ale to nie oznacza, że potrafi w pełni zastąpić przewagi poleceń natywnych w zakresie stabilności.

Tutaj **na przykładzie modułu [docker](/pl/mod/docker.md)**:

- `x docker` potrafi wykonać wszystkie podpolecenia dockera, ale moduł skupia się głównie na zarządzaniu typowymi zasobami, takimi jak obrazy, kontenery, sieci i logi.
- Dla tych typowych scenariuszy x-cmd udostępnia krótsze aliasy (na przykład `img` wskazuje na `image`; w środowiskach interaktywnych `x docker` można skrócić do `xd`) oraz bogatsze ulepszenia wizualizacji.
- W scenariuszach skryptowych polecenia natywne `docker` pozostają pierwszym wyborem przy równych warunkach.

**Wartość wprowadzenia `x docker`:**

1. **Bardziej przyjazne doświadczenie interaktywne:** x-cmd daje krótsze polecenia, aliasy i ulepszenia wizualizacji, upraszczając typowe operacje.
2. **Odciążenie od aktualizacji poleceń natywnych:** natywne polecenia instalowane na poziomie systemu aktualizują się rzadziej, by zachować stabilność. x-cmd może aktualizować się częściej, dostarczając niekluczowe ulepszenia doświadczenia i optymalizacje skryptów, bez wpływu na stabilność poleceń natywnych.
3. **Pobieranie i używanie rozszerzeń poleceń zewnętrznych na żądanie:** x-cmd wykorzystuje zalety skryptów shella, by wygodnie wywoływać polecenia zewnętrzne i rozszerzać swoją funkcjonalność. Tych możliwości zwykle nie da się łatwo wbudować w polecenia natywne ze względu na ograniczenia rozmiaru binariów. x-cmd może pobrać odpowiednie polecenia zewnętrzne na żądanie, uzyskując ulepszenie funkcjonalności.

Podsumowując, `x docker` i `docker` to dwa różne narzędzia. Choć przy projektowaniu `x docker` kładziemy duży nacisk na zgodność pojęciową i unikamy pomyłek wynikających z tego samego pojęcia o różnych implementacjach, mamy nadzieję, że użytkownicy nie będą traktować go jako zamiennika działającego w położeniu.

Podobnie powyższe zasady i rozumowanie można rozszerzyć na inne moduły, takie jak `x git` <sup><code>xg</code></sup> wobec `git`, `x lua` wobec `lua`

## [Wesprzyj nas](/pl/start/support-us.md)

- X-CMD to duży i ciekawy zbiór narzędzi zgodny z filozofią Unixa.
- Moim celem jest zbudować z niego bezpieczny, przejrzysty i potężny zestaw narzędzi.
- Zaczynał się od Basha, ale ukształtował w shell/awk, bezproblemowo wplatając się we współczesne ekosystemy skryptowe, otwartoźródłowe narzędzia binarne, usługi chmurowe oraz AI/LLM.
- Oparty na środowiskach Unix/POSIX, X-CMD stanie się nieodłącznym asystentem wolnych deweloperów open source, zbierając mądrość zbiorową i torując drogę wyobraźni i kreatywności, otwierając nieskończone możliwości.

Teraz zapraszamy wszystkich do:

- Szybkiej instalacji: `eval "$(curl https://get.x-cmd.com)"`
- Bardziej szczegółowych informacji o instalacji: [start/install](/pl/start/.md)
- Wsparcia nas [bardziej](/pl/start/support-us.md) (poleć znajomym, postaw gwiazdkę, wykup nasze usługi Hub)

Dziękujemy za wsparcie!
