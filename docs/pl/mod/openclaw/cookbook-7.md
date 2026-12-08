---
url: /pl/mod/openclaw/cookbook-7.md
---

## 🛠️ Szybki start: zbuduj własnego prywatnego asystenta AI

::: danger ⚠️ Ostrzeżenie bezpieczeństwa
OpenClaw (dawniej Clawdbot) i jego funkcje związane z agentami mogą stwarzać pewne ryzyko.<br>Aby zapobiec wymknięciu się agentów spod kontroli lub ich ciągłemu działaniu, X-CMD udostępnia narzędzie "ostatniej szansy" [`x gram`](https://x-cmd.com/mod/gram).

To narzędzie może działać jak "hamulec awaryjny" i wykonać następujące operacje:
- Wymuszone wyłączenie: natychmiast zatrzymuje wszystkie powiązane procesy agentów;
- Zachowanie danych: archiwizuje dane pamięci agenta;
- Dokładne czyszczenie: czyści oryginalny katalog wykonania, eliminując ryzyko automatycznego odtworzenia.

Powiązane lektury: [[0201] Nie uruchamiaj clawdbot openclaw jako root! x-cmd 0.7.15, jedno polecenie zabija wszystkie działające agenty](https://x-cmd.com/blog/260201)
:::

### 🛠️ Zainstaluj OpenClaw

Dzięki x-cmd możesz jednym poleceniem zainstalować zależności i narzędzia Skill, sprowadzając złożony proces instalacji do jednego kroku:

```sh
x openclaw --install
```

⚠️ Choć OpenClaw jest niezwykle potężny, jego adaptacja do lokalnego ekosystemu nie jest jeszcze idealna, a wiąże się z wrażliwymi uprawnieniami do sterowania komputerem. **Zdecydowanie odradzamy instalowanie go na komputerach osobistych z ważnymi danymi.**

---

### Użyj Ollama do sterowania OpenClaw

Jeśli nie masz Ollama, możesz zainstalować je poleceniem `x ollama install`.

#### 1. Pobierz model lokalny

Do szybkiej weryfikacji w tym demo posłużymy się modelem llama3.2:3b:

```bash
x ollama pull llama3.2:3b
```

Oficjalna rekomendacja: dla lepszego wykonywania logiki zaleca się modele o dużym oknie kontekstowym (sugerowane 64k tokenów lub więcej).

#### 2. Konfiguracja i uruchomienie jednym poleceniem

Jedno polecenie automatycznie kończy konfigurację i uruchamia gateway:

```bash
x ollama launch openclaw
```

![Korzystanie z Ollama](/pl/image/mod/openclaw.7_1.webp)

W otwartym interaktywnym interfejsie terminala potwierdź model i naciśnij Tab, aby przejść do następnego kroku:

- Dla użytkowników ze skonfigurowanym OpenClaw: OpenClaw od razu wywoła wybrany model lokalny i uruchomi gateway. Możesz następnie odwiedzić `http://127.0.0.1:18789` w przeglądarce, aby sprawdzić, czy wdrożenie się powiodło.
- Dla użytkowników OpenClaw po raz pierwszy: system wykryje brakujące konfiguracje i automatycznie przejdzie w tryb "Onboarding Wizard", który poprowadzi Cię przez inicjalizację. Poniższe kroki opisują konfigurację.

### Skonfiguruj OpenClaw (przy pierwszym użyciu)

Jeśli uruchamiasz to po raz pierwszy, wykonaj poniższe kroki, aby uzupełnić podstawowe ustawienia:

#### 1. Wybierz tryb konfiguracji

Po przeczytaniu i zaakceptowaniu warunków wybieramy "Quickstart":

*   **Quickstart**: automatycznie prowadzi cię przez podstawową konfigurację, którą później można zmienić poleceniem `configure`.
*   **Manual**: odpowiedni dla zaawansowanych użytkowników, którzy chcą dostosować szczegółowe ustawienia.

#### 2. Wybierz swój model AI

W kroku "Config handling" wybierz "Use existing values", aby użyć modelu Ollama wskazanego w poleceniu `launch`.

#### 3. Pomiń konfigurację oprogramowania czatu (opcjonalnie)

Kreator zapyta, czy chcesz skonfigurować oprogramowanie czatu. Aby szybko uruchomić proces, możemy na razie **pominąć** ten krok i skupić się na tym, aby interfejs webowy zaczął działać.

![Konfiguracja oprogramowania społecznościowego](/pl/image/mod/openclaw.6_5.webp)

### 4. Skonfiguruj skills i hooki

W trakcie działania kreatora system zapyta, czy chcesz skonfigurować gotowe "skills".

*   **Instalacja skills**: możesz po prostu potwierdzić instalację. Kreator zwykle pyta, którego menedżera pakietów chcesz użyć; jeśli masz zainstalowany Node.js, wybierz **npm**.
*   **Wybór funkcji**: możesz wybrać skills na podstawie ich opisów albo po prostu je pominąć (zawsze możesz je zainstalować później w rozmowie).

![Konfiguracja Skills](/pl/image/mod/openclaw.2_2.webp)

Na koniec kreator zapyta, czy chcesz włączyć trzy ważne wtyczki. Zalecamy włączyć wszystkie:

*   **`boot-md` (Bootstrapping)**: automatycznie ładuje tekst Markdown przy każdym uruchomieniu bota. Możesz tu zapisać własne reguły, preferencje albo tło projektu.
*   **`command-logger` (Command Log)**: zapisuje kluczowe operacje wykonywane w terminalu. Bardzo przydatne przy rozwiązywaniu problemów i późniejszym przeglądaniu.
*   **`session-memory` (Session Memory)**: zapisuje stany rozmów, dzięki czemu bot "pamięta" poprzedni kontekst po restarcie.

Po konfiguracji wybierz **Web UI** i odwiedź `http://127.0.0.1:18789` w przeglądarce, aby sprawdzić, czy wdrożenie się powiodło.

---

Modele lokalne ≠ omnipotentne. Jeśli chodzi o "absolutną inteligencję", mogą jeszcze nie dorównywać czołówce chmurowej, ale w trzech wymiarach **bezpieczeństwa, kontroli i niskiego kosztu** modele lokalne mają przewagę.

Gdy agent AI zaczyna przejmować Twój komputer, **prywatność i koszt są zdecydowanie ważniejsze niż rankingi modeli.** Ollama + OpenClaw to może nie najefektowniejsze rozwiązanie, ale jest opcją "uspokajającą przy długoterminowym użyciu".
