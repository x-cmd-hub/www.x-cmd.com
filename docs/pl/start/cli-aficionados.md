---
url: /pl/start/cli-aficionados.md
---

# O x-cmd

`x-cmd` (wymawiane „x command") to **zestaw narzędzi wiersza poleceń i biblioteka** napisana w `POSIX shell`, zaprojektowana tak, aby pomóc użytkownikom sprawniej i wygodniej realizować zadania w wierszu poleceń.

`x-cmd` organizuje kod wewnętrznie jako [mod (moduły)](/pl/mod/.md), a na zewnątrz wywołuje różne moduły funkcjonalne poleceniami `x <mod>`, na przykład [`x ip`](/pl/mod/ip.md) wywołuje funkcje związane z informacjami o IP.

## Główne moduły

::::ul
:::li Optymalizacja tradycyjnych narzędzi poleceń
Opakowanie tradycyjnych narzędzi, aby uczynić je wygodniejszymi w użyciu i zapewnić czytelniejsze wyjście, na przykład [`x ping`](/pl/mod/ping.md), [`x cd`](/pl/mod/cd.md), [`x apt`](/pl/mod/apt.md), [`x git`](/pl/mod/git.md)
:::

:::li Menedżer pakietów
[Menedżer pakietów](/pl/pkg/get-started.md) działający bez uprawnień `root`, zaimplementowany w `POSIX shell` i `awk`, pozwalający lekko i bezpiecznie pozyskiwać oraz używać zewnętrznych narzędzi open source (takich jak [`node`](/pl/pkg/node.md), [`fzf`](/pl/pkg/fzf.md), [`nvim`](/pl/pkg/nvim.md))
:::

:::li Lekkie CLI skryptowe
Integracja typowych funkcji wiersza poleceń, udostępnianych w sposób lżejszy i wydajniejszy, na przykład [`x theme`](/pl/mod/theme.md), [`x tldr`](/pl/mod/tldr.md), [`x ws`](/pl/mod/ws.md), [`x openai`](/pl/mod/openai.md)
:::
::::

## Jako zestaw narzędzi wiersza poleceń

W interaktywnych scenariuszach wiersza poleceń `x-cmd` jest „Rękawicą Nieskończoności" „uniwersum wiersza poleceń", a moduły — pojedynczymi „Kamieniami Nieskończoności":

::::ul
:::li x theme
Upiększa wiersz poleceń, oferując ponad 130 motywów znaku zachęty, funkcje `symbol`, funkcje `emoji` i funkcjonalność `transient`

![x theme](/pl/image/start/other-theme.webp)
:::

:::li x advise
Dopełnia częściowe polecenia, pozwala użyć klawisza `Tab` do uzyskania pozycji dopełniania poleceń i odpowiadających im podpowiedzi

![x advise](/pl/image/start/other-advise.en.webp)
:::

:::li x install / x pkg
Pobiera i instaluje zewnętrzne narzędzia programowe, zapewniając metody instalacji dla 1000 narzędzi

![x install](/pl/image/start/other-install.en.webp)
:::

:::li Moduły AI
`x openai` i inne moduły mają dostęp do `openai` i innych `LLM`, na przykład do korzystania z usług `ChatGPT` w wierszu poleceń

![@gpt](/pl/image/start/other-gpt.en.webp)
:::
::::

## Jako biblioteka narzędzi shella

`x-cmd` może być używany jako biblioteka narzędzi `POSIX shell`, dostarczając ważnych, a brakujących współcześnie funkcji do pisania skryptów:

- Użyj modułów `x jq` i `x yq`, aby automatycznie pobrać `jq` i `yq` i przetwarzać dane json/yml pozyskane z API sieciowych przy minimalnym wpływie na środowisko
- Użyj interaktywnych komponentów Terminal UI z modułu `x ui`, aby wzbogacić doświadczenie interakcji skryptu przy minimalnych zależnościach

::: warning Niezalecane jako biblioteka przed v1
- **Obecnie nacisk rozwoju pada na moduły aplikacji**. Planujemy szybko gromadzić praktyczne doświadczenia z modułami aplikacji, doprecyzowywać wymagania i równowagę elementów projektu oraz stale dopracowywać interfejs i projekt `x-cmd` jako biblioteki
- **Przed v1 nie gwarantujemy kompatybilności w przyszłości**. Choć staramy się zachować zgodność w przyszłości dla modułów udokumentowanych jako publiczne, ostatecznie na rzecz prostoty i doświadczeń użytkownika przed v1 interfejsy biblioteki będą stale upraszczane i dostosowywane
- Wciąż szukamy najlepszych sposobów wywoływania funkcji biblioteki w różnych `POSIX shell`, wprowadzając wyważone zmiany na podstawie wydajności, wydajności współczesnego sprzętu, scenariuszy użycia i innych czynników
:::

## x-cmd a polecenia natywne

W przypadku tradycyjnych narzędzi i poleceń natywnych (takich jak `ping`) odpowiadające im moduły x-cmd nie są zamiennikami, lecz **ulepszeniami** — jak Iron Man i Tony:

- Moduły `x-cmd` koncentrują się na poprawie wrażeń z najczęściej używanych funkcji poleceń natywnych (około 20%), nie obejmując — i nie musząc obejmować — całej ich funkcjonalności
- Zainstalowane w systemie polecenia natywne stawiają zwykle na **stabilność**; moduły `x-cmd` koncentrują się raczej na wygodnej **interakcji i doświadczeniu użytkownika**
- Dla funkcji, których w natywnych poleceniach nie wygodnie integrować, `x-cmd` wykorzystuje zalety skryptów `shell`, aby pobierać zewnętrzne narzędzia programowe na żądanie i rozszerzać ich funkcjonalność

Weźmy przykład modułu `x docker`:
- Polecenie `x docker` potrafi wykonać wszystkie podpolecenia `docker`; rozbudowa modułu skupia się głównie na obrazach, kontenerach, sieciach, logach i innych typowych funkcjach
- `x docker` oferuje bogatsze rozbudowy wizualizacji, na przykład `x docker ps` do oglądania i zarządzania kontenerami `docker` przez interaktywną aplikację w wierszu poleceń
- Typowe polecenia mają krótsze aliasy; na przykład `x docker` można skrócić do `xd`, a `x docker image` do `xd img`

## Bezpieczeństwo i prywatność

::::ul
:::li Przejrzystość kodu
Zaimplementowany w `shell` i `awk`, każdą linię kodu można przejrzeć i zweryfikować
:::

:::li Niezawodne źródła pakietów
Pakiety w systemie pkg są potwierdzane przez zespół `x-cmd` na podstawie oficjalnych źródeł i przepakowywane, by ograniczyć potencjalne problemy bezpieczeństwa
:::

:::li Priorytet sandboxa kontenerowego
Priorytetowo izolujemy aplikacje i usługi w środowiskach sandbox, aby zmniejszyć ryzyko i wzmocnić bezpieczeństwo
:::

:::li Bezpieczna kontrola uprawnień
Priorytetowo wybieramy technologie z wbudowanymi mechanizmami kontroli uprawnień, takie jak `Deno` i `WASM`, aby zapewnić bezpieczeństwo środowiska wykonania
:::

:::li Ograniczone udostępnianie danych
Zaprojektowane usługi używają i udostępniają wyłącznie absolutnie niezbędne informacje podczas zbierania, przesyłania i przetwarzania danych. Na przykład przy korzystaniu z usług odpytywania o adres MAC przesyłane są tylko pierwsze dziesięć znaków adresu MAC urządzenia
:::
::::

## Na koniec

Zespół `x-cmd`, kierując się filozofią `Unix`, dąży do tego, by `x-cmd` był bezpiecznym, przejrzystym, potężnym i ciekawym zestawem narzędzi.

`x-cmd` zaczął od `bash`, ukształtował się w `shawk` i miesza z nowoczesnymi ekosystemami skryptowymi, binarnymi narzędziami open source, usługami chmurowymi i AI/LLM. Oparta na środowiskach `Unix/POSIX`, `x-cmd` ostatecznie stanie się Rękawicą Nieskończoności dla deweloperów open source — zbierając mądrość zbiorową w dłoni, usuwając przeszkody wyobraźni i kreatywności oraz otwierając nieskończone możliwości.

- Szybka instalacja: `eval "$(curl https://get.x-cmd.com)"`
- Szczegółowy przewodnik instalacji: [start/install](/pl/start/.md)
- Czekamy na gwiazdki na `Github` albo na polecenie `x-cmd` znajomym
