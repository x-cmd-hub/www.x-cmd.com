---
url: /pl/mod/claude/cookbook-9.md
---

# Automatyczna konfiguracja serwerów MCP i pakietów Skills w Claude Code - kompletny przewodnik x claude create

## ✨ Główne możliwości: konfiguracja środowiska w jednym miejscu

`x claude cr` automatycznie skonfiguruje dla Ciebie następujące podstawowe elementy:

- 🔌 **Serwery MCP**: automatyczna instalacja i konfiguracja najbardziej praktycznych serwerów Model Context Protocol.
- 🎯 **System pakietów Skills**: wstępna instalacja praktycznych pakietów Skills, takich jak projektowanie frontendu czy tworzenie skilli, aby rozszerzyć zawodowe możliwości Claude.
- 🛠️ **Zestaw narzędzi deweloperskich**: integracja Chrome DevTools, narzędzi analizy kodu i tym podobnych, tworząca kompletne środowisko deweloperskie.

## 🚀 Szybki start

### 1️⃣ Podstawowe środowisko: gotowe jednym kliknięciem

Uruchom poniższe polecenie w katalogu głównym projektu, aby szybko skonfigurować standardowe środowisko deweloperskie:

```bash
x claude cr
```

Spowoduje to automatyczną konfigurację:
- 🐙 **GitHub MCP**: bezpośrednie odczytywanie kodu repozytorium GitHub, tworzenie PR-ów i zarządzanie Issues w rozmowie.
- 🧠 **Memory MCP**: nadanie Claude długoterminowej pamięci, dzięki której pamięta specyfikacje projektu i Twoje preferencje.
- 💭 **Sequential-thinking MCP**: włączenie trybu „głębokiego myślenia", który sprawia, że kroki AI są bardziej rygorystyczne przy obsłudze złożonej logiki.
- 📁 **Filesystem MCP**: zapewnienie bezpieczniejszych i bardziej zgodnych możliwości pracy z plikami lokalnymi.
- 🎨 **Pakiety Skills**: wstępna instalacja narzędzi do projektowania frontendu i tworzenia skilli, aby AI lepiej rozumiało realia biznesowe.

### 2️⃣ Tryb zaawansowany: dostosuj do swoich potrzeb

Jeśli jesteś deweloperem full-stack albo potrzebujesz konkretnych zestawów narzędzi, wspieramy też bardziej elastyczne konfiguracje:

*   **Chcesz możliwości sterowania przeglądarką?** (scraping stron, testy interfejsu)
    ```bash
    x claude cr --chrome
    ```
*   **Potrzebujesz głębokiej analizy kodu?** (użyj silnika Serena do sugestii refaktoryzacji)
    ```bash
    x claude cr --serena
    ```
*   **Chcesz mieć wszystko?** (zainstaluj wszystkie dostępne narzędzia i zbuduj pełną konfigurację)
    ```bash
    x claude cr --all
    ```

## ❓ Najczęściej zadawane pytania (FAQ)

### P1: Jeśli mam już skonfigurowany Claude Code, czy uruchomienie tego nadpisze moją konfigurację?

**Możesz być spokojny, nie nadpisze jej.** `x claude cr` stosuje strategię konfiguracji przyrostowej. Inteligentnie wykrywa istniejące serwery MCP i narzędzia, **instalując wyłącznie brakujące elementy**. Twoje oryginalne konfiguracje zostaną zachowane.

### P2: Co zrobić, jeśli podczas instalacji wystąpi błąd?

Zwykle wynika to z braku podstawowych zależności (takich jak `npm` lub `python`). `x claude cr` spróbuje naprawić problem automatycznie, ale jeśli to nie zadziała, sprawdź połączenie sieciowe lub uprawnienia. Problem możesz też zdiagnozować poleceniem `x claude doctor` (jeśli ta funkcja jest dostępna) albo przejrzeć logi.

### P3: Jak usunąć te konfiguracje?

`x claude cr` skupia się na „instalacji". Jeśli chcesz usunąć serwer MCP, możesz skorzystać z polecenia zarządzania MCP w Claude Code:

```bash
x claude mcp remove <server-name>
```

Albo po prostu ręcznie edytować pliki konfiguracyjne.

### P4: Czym jest Sequential-thinking i do czego służy?

To potężne narzędzie MCP. Wymusza na Claude przeprowadzenie ustrukturyzowanego rozumowania logicznego w ukrytym bloku przed wygenerowaniem kodu. **W przypadku złożonych zadań refaktoryzacyjnych lub problemów algorytmicznych włączenie tej funkcji może znacząco zmniejszyć wskaźnik halucynacji AI i poprawić dokładność kodu.**
