---
url: /pl/mod/openclaw/cookbook-2.md
---

# Konfiguracja 1: zacznij od połączenia z dużym modelem językowym i szybkiego skorzystania ze strony zarządzania

::: danger ⚠️ Ostrzeżenie bezpieczeństwa
OpenClaw (dawniej Clawdbot) i jego możliwości związane z agentami mogą nieść ze sobą inherentne ryzyka.<br>
Aby zapobiec wymknięciu się agentów spod kontroli lub ich nieoczekiwanemu utrzymywaniu, X-CMD udostępnia narzędzie "zabezpieczenia awaryjnego": [`x gram`](https://x-cmd.com/mod/gram).

To narzędzie działa jak "hamulec awaryjny" i potrafi wykonać następujące czynności:
- Wymuszone zakończenie: natychmiast ubija wszystkie powiązane procesy agentów;
- Zachowanie danych: archiwizuje dane pamięci agenta;
- Głębokie czyszczenie: usuwa oryginalny katalog wykonania, aby wyeliminować ryzyko automatycznego odtworzenia.

Powiązane lektury: [[0201] Nie uruchamiaj OpenClaw jako root! Wydano X-CMD v0.7.15: zabij wszystkie działające agenty jednym poleceniem](https://x-cmd.com/blog/260201)
:::

Konfiguracja nie jest trudna, wymaga tylko trochę cierpliwości ~ Aby cały proces był bardziej uporządkowany i zrozumiały, podzieliliśmy konfigurację na dwie główne części:

1. Aby połączyć się z mózgiem AI, musisz skonfigurować uwierzytelnianie dostępu do dużych modeli językowych.
2. Aby odbierać informacje z oprogramowania społecznościowego, musisz skonfigurować logowanie do oprogramowania społecznościowego.

Nasz samouczek najpierw pomoże ci przejść krok 1, bo po jego ukończeniu będziesz mógł od razu wysyłać wiadomości testowe w terminalu lub w interfejsie webowym, osiągając pierwszy kamień milowy, a potem podłączysz oprogramowanie społecznościowe.

Zwróć uwagę, że stosunkowo bardziej złożony drugi krok nie jest bezwzględnie konieczny -- jeśli masz własny serwer i korzystasz ze strony zarządzania do wysyłania wiadomości.
<!--

## Skonfiguruj klucz API openai, claude, gemini

```bash
x openclaw setup --openai <key>
x openclaw setup --gemini <key>
x openclaw setup --glm <key>
x openclaw setup --kimi <key>
``` -->

## Użyj oficjalnego kreatora konfiguracji

```bash
x openclaw onboard
```

### 1. Wybierz tryb konfiguracji

Po uruchomieniu przeczytaj i zaakceptuj warunki, a zobaczysz dwie opcje:

*   **Szybki start**: zalecana opcja. Automatycznie prowadzi cię przez podstawową konfigurację, którą później można zmienić poleceniem `x openclaw configure`.
*   **Ręczny**: odpowiedni dla zaawansowanych użytkowników, którzy chcą dostosować wybrane elementy.

Tutaj wybieramy **Szybki start**.

### 2. Wybierz swój model AI

W zależności od stanu konta API wybierz odpowiedniego dostawcę (OpenAI, Gemini, Claude, Kimi itd.) oraz konkretny typ modelu.

![Configure Model](/pl/image/mod/openclaw.2_1.webp)

### 3. Pomiń konfigurację oprogramowania społecznościowego (opcjonalnie)

Kreator zapyta, czy chcesz skonfigurować oprogramowanie społecznościowe. Aby szybko uruchomić proces, możemy na razie **pominąć** ten krok i skupić się na tym, aby interfejs webowy zaczął działać.

![Social Software Configuration](/pl/image/mod/openclaw.6_5.webp)

### 4. Skonfiguruj skills i hooki

W trakcie działania kreatora system zapyta, czy chcesz skonfigurować gotowe "skills".

*   **Instalacja skills**: możesz po prostu potwierdzić instalację. Kreator zwykle pyta, którego menedżera pakietów chcesz użyć; jeśli masz zainstalowany Node.js, wybierz **npm**.
*   **Wybór funkcji**: możesz wybrać preferowane skills na podstawie ich opisów albo od razu je pominąć (zawsze możesz je zainstalować później w rozmowie).

![Configure Skills](/pl/image/mod/openclaw.2_2.webp)

Na koniec kreator zapyta, czy chcesz włączyć trzy ważne wtyczki. Zalecamy włączyć wszystkie:

*   **`boot-md` (Boot Guide)**: automatycznie ładuje tekst Markdown przy każdym uruchomieniu bota. Możesz tu zapisać własne reguły, preferencje albo tło projektu.
*   **`command-logger` (Command Log)**: zapisuje kluczowe operacje wykonywane w terminalu. Bardzo przydatne przy rozwiązywaniu problemów i późniejszym przeglądaniu.
*   **`session-memory` (Session Memory)**: zapisuje stany rozmów, dzięki czemu bot "pamięta" poprzedni kontekst po restarcie.

## Uruchom gateway

Po konfiguracji wykonaj następujące polecenie, aby uruchomić usługę:

```bash
x openclaw gateway
```

![Start Gateway](/pl/image/mod/openclaw.2_3.webp)

Jeśli Twój system to Linux, a systemd nie jest zainstalowany, możesz uruchomić usługę następującym poleceniem:

```bash
x openclaw start
```

Twój pierwszy kamień milowy został osiągnięty! Otwórz przeglądarkę i odwiedź: http://127.0.0.1:18789/chat. Możesz już zacząć pracę z asystentem AI na stronie.

## Chroń swój serwer certyfikatem SSL

Jeśli jesteś na samodzielnym serwerze i masz własną domenę, możesz użyć certbot do podpisania certyfikatu SSL, który ochroni twój serwer.

```bash
# Zainstaluj certbot
x env use certbot
certbot
```
