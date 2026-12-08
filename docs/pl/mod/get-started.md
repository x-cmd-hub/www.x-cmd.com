---
url: /pl/mod/get-started.md
---

# Czym jest mod (moduł) w x-cmd

W **X-CMD** funkcje są uporządkowane w **moduły (mod)**. Każdy moduł to niezależna jednostka funkcjonalna o stosunkowo jasnym wejściu i wyjściu. Użytkownik nie musi zajmować się wewnętrzną logiką implementacji — wystarczy, że użyje prostego sposobu wywołania. Na przykład:

```bash
x path   # Otwórz narzędzie TUI do zarządzania PATH udostępniane przez X-CMD
x ip     # Pobierz lokalne i publiczne adresy IP
x ascii  # Zobacz tabelę kodów ASCII
```

Taki projekt pozwala użytkownikom elastycznie łączyć moduły jak „klocki" i szybko budować przepływy pracy dopasowane do swoich potrzeb.

---

**Zarówno ludzie, jak i agenci AI mogą wywoływać te moduły przez jeden interfejs `x <mod>`. Ten projekt jest szczególnie ważny w epoce AI:**

::::ul
:::li Wspólny język dla ludzi i AI
Tradycyjne narzędzia CLI różnią się składnią i konwencją argumentów — trudno je zapamiętać, a AI łatwo popełnia błąd.<br>
`x <mod>` daje jednolitą gramatykę, którą rozumieją i używają zarówno ludzie, jak i agenci AI — to samo polecenie możesz wpisać ręcznie albo wygenerować i uruchomić przez AI, bez żadnego tłumaczenia.
:::

:::li Automatyczna instalacja na żądanie, zero ręcznej konfiguracji
Agenci AI często potrzebują narzędzi takich jak jq, python czy ffmpeg, żeby dokończyć zadanie. Jeśli nie są zainstalowane, praca staje.<br>
Moduły X-CMD automatycznie pobierają potrzebne narzędzia przy pierwszym wywołaniu — bez uprawnień root. AI nie musi się zastanawiać, „jak to zainstalować"; po prostu działa.
:::

:::li Spójność między platformami
To samo polecenie `x <mod>` zachowuje się identycznie na macOS, Linuksie i w kontenerach.<br>
Dla AI oznacza to, że raz generujesz polecenie i uruchamiasz je wszędzie — nie jest potrzebna żadna logika specyficzna dla platformy.
:::

:::li Wszystko w komplecie
Jeden skrypt instalacyjny odblokowuje ponad 100 modułów: wywołania API chmurowych, zarządzanie pakietami, operacje Git, przetwarzanie danych i nie tylko.<br>
Daj agentowi AI świeżą maszynę, zainstaluj X-CMD, a dostanie kompletny zestaw narzędzi — nie trzeba instalować i konfigurować narzędzi pojedynczo.
:::
::::

## Klasyfikacja modułów i ich funkcje

Moduły udostępniane przez X-CMD można w przybliżeniu podzielić na następujące kategorie:

::::ul
:::li Agenci AI i duże modele
Wywołuj popularne duże modele, lokalne silniki wnioskowania lub uruchamiaj agentów AI do zadań programistycznych wprost z wiersza poleceń.

- **Agenci AI**: [openclaw](/pl/mod/openclaw), [claude](/pl/mod/claude), [codex](/pl/mod/codex)
- **Duże modele w chmurze**: [openai](/pl/mod/openai), [gemini](/pl/mod/gemini), [moonshot](/pl/mod/moonshot)
- **Duże modele lokalne**: [llmf](/pl/mod/llmf), [ollama](/pl/mod/ollama), [whisper](/pl/mod/whisper)
:::

:::li Podstawowe funkcje i opakowania
Te moduły udostępniają często potrzebne **podstawowe funkcje shell/awk**, które ułatwiają pisanie skryptów i codzienną pracę.

- **Przetwarzanie tekstu**: moduł [str](/pl/mod/str)
- **Asercje testowe**: moduł [assert](/pl/mod/assert)
:::

:::li Rozszerzanie poleceń systemowych
Rozszerzają i modyfikują istniejące narzędzia systemowe, czyniąc je bardziej intuicyjnymi i przyjaznymi.

- **Rozszerzenia menedżerów pakietów**: [apt](/pl/mod/apt), [apk](/pl/mod/apk), [dnf](/pl/mod/dnf), [pacman](/pl/mod/pacman), [brew](/pl/mod/brew)
- **Rozszerzenia narzędzi systemowych**: takie jak [ps](/pl/mod/ps), [id](/pl/mod/id)
- **Kompresja i rozpakowywanie**: [z/uz](/pl/mod/zuz)
:::

:::li Pobieranie i rozszerzanie narzędzi wiersza poleceń
X-CMD daje jednolity mechanizm pozyskiwania i rozszerzania istniejących narzędzi:

- **Rozszerzenia oparte na pkg**: takie jak [jq](/pl/mod/jq), [python](/pl/mod/python), [ffmpeg](/pl/mod/ffmpeg)
- **Rozszerzenia oparte na oficjalnych skryptach**: takie jak [asdf](/pl/mod/asdf), [brew](/pl/mod/brew)
:::

:::li Lekki klient usług chmurowych
Lekkie klienty zaimplementowane w shell/awk/curl do szybkiego wywoływania usług chmurowych i API.

- **Hosting kodu**: [GitHub](/pl/mod/gh), [Gitee](/pl/mod/gt), [GitLab](/pl/mod/gl)
- **Usługi chmurowe**: [gddy](/pl/mod/gddy) dla GoDaddy, [bwh](/pl/mod/bwh) dla Bandwagon
- **Usługi SaaS i dane**: [shodan](/pl/mod/shodan), [hn](/pl/mod/hn), [cht](/pl/mod/cht), [tldr](/pl/mod/tldr)
:::

:::li Moduły do rozwoju, testowania i obsługi
Te moduły są skierowane do profesjonalistów i obejmują różne obszary, od zarządzania środowiskiem po upiększanie terminala:

- **Narzędzia deweloperskie**: [git](/pl/mod/git), [gitconfig](/pl/mod/gitconfig), [githook](/pl/mod/githook)
- **Zarządzanie środowiskiem**: narzędzia do zarządzania pakietami bez uprawnień [pkg](/pl/pkg/), [env](/pl/mod/env)
- **Obsługa i upiększanie**: moduły motywów terminala dla środowisk wieloserwerowych [theme](/pl/mod/theme)
- **Narzędzia pomocnicze**: [ascii](/pl/mod/ascii)
:::
::::
