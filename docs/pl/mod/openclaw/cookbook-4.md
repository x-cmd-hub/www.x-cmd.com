---
url: /pl/mod/openclaw/cookbook-4.md
---

# 🚀 Szybki start: używanie OpenClaw w WhatsApp

::: danger ⚠️ Ostrzeżenie bezpieczeństwa
OpenClaw (dawniej Clawdbot) i jego możliwości związane z agentami mogą nieść ze sobą inherentne ryzyka.<br>
Aby zapobiec wymknięciu się agentów spod kontroli lub ich nieoczekiwanemu utrzymywaniu, X-CMD udostępnia narzędzie "zabezpieczenia awaryjnego": [`x gram`](https://x-cmd.com/mod/gram).

To narzędzie działa jak "hamulec awaryjny" i potrafi wykonać następujące czynności:
- Wymuszone zakończenie: natychmiast ubija wszystkie powiązane procesy agentów;
- Zachowanie danych: archiwizuje dane pamięci agenta;
- Głębokie czyszczenie: usuwa oryginalny katalog wykonania, aby wyeliminować ryzyko automatycznego odtworzenia.

Powiązane lektury: [[0201] Nie uruchamiaj OpenClaw jako root! Wydano X-CMD v0.7.15: zabij wszystkie działające agenty jednym poleceniem](https://x-cmd.com/blog/260201)
:::

Chcesz asystenta AI, który działa cały czas w WhatsApp? Niezależnie od tego, czy pomaga pisać kod, tłumaczyć dokumenty, czy po prostu rozmawia, **OpenClaw** (dawniej Clawdbot) płynnie wprowadza możliwości dużych modeli na Twój telefon przez protokół WhatsApp Web.

Ten samouczek poprowadzi Cię prosto do praktyki, pomijając żmudną teorię.

## 🛠️ Krok pierwszy: zainstaluj clawdbot/openclaw

Aby wygodniej korzystać z clawdbot/openclaw, stworzyliśmy moduł openclaw. Użytkownicy mogą go zainstalować i używać jednym poleceniem:

```bash
x openclaw --install
```

Zwróć uwagę, że to polecenie oprócz samego openclaw instaluje także typowe narzędzia wiersza poleceń wymagane do jego działania, na przykład narzędzia do wysyłania i odbierania wiadomości. Ponadto jeśli jesteś na macOS, użyje też brew do instalacji narzędzi specyficznych dla macOS.

> Jeśli nie masz brew, możesz uruchomić `x i brew`, aby szybko zainstalować brew.

---

## Konfiguracja za pomocą oficjalnego kreatora

```bash
x openclaw onboard
```

### 1. Wybierz tryb konfiguracji

Po uruchomieniu przeczytaj i zaakceptuj warunki, a zobaczysz dwie opcje:

*   **Szybki start**: zalecana opcja. Automatycznie prowadzi cię przez podstawową konfigurację, którą później można zmienić poleceniem `x openclaw configure`.
*   **Ręczny**: odpowiedni dla zaawansowanych użytkowników, którzy chcą dostosować szczegóły.

Tutaj wybieramy **Szybki start**.

### 2. Wybierz swój model AI

W zależności od stanu konta API wybierz odpowiedniego dostawcę (OpenAI, Gemini, Claude, Kimi itd.) oraz konkretną wersję modelu.

![Configure Model](/pl/image/mod/openclaw.2_1.webp)

### 3. Podłącz WhatsApp (zeskanuj kod QR, aby się zalogować)

Po wybraniu WhatsApp w tym kroku terminal wyświetli kod QR. Otwórz WhatsApp na telefonie -> **Ustawienia** -> **Połączone urządzenia** -> **Połącz urządzenie** i zeskanuj kod QR w terminalu.
Po udanym skanowaniu terminal wyświetli `WhatsApp logged in`.

![Configure Model](/pl/image/mod/openclaw.5_2.webp)

### 4. Skonfiguruj skills i hooki

W trakcie działania kreatora system zapyta, czy chcesz skonfigurować gotowe "skills".

*   **Instalacja skills**: możesz po prostu potwierdzić instalację. Kreator zwykle pyta, którego menedżera pakietów chcesz użyć; jeśli masz zainstalowany Node.js, wybierz **npm**.
*   **Wybór funkcji**: możesz wybrać preferowane skills na podstawie ich opisów albo je pominąć (zawsze możesz je zainstalować później w rozmowie).

![Configure Skills](/pl/image/mod/openclaw.2_2.webp)

Na koniec kreator zapyta, czy chcesz włączyć trzy ważne wtyczki; zalecamy włączyć wszystkie:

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

Po uruchomieniu możesz rozmawiać z asystentem AI w WhatsApp.

![Connect test](/pl/image/mod/openclaw.4_1.webp)

---

## ❓ Najczęściej zadawane pytania (FAQ)

| Pytanie | Rozwiązanie |
| :------- | :------- |
| **Kod QR wyświetla się jako niesamowite znaki?** | Spróbuj powiększyć okno terminala albo przełącz się na terminal obsługujący UTF-8 (np. iTerm2, VS Code Terminal). |
| **Częste rozłączenia?** | Upewnij się, że urządzenie z OpenClaw nie przechodzi w tryb uśpienia i ma stabilne połączenie sieciowe. |
| **Bot nie odpowiada?** | Sprawdź logi `x openclaw serve`. Jeśli to czat grupowy, domyślnie musisz **@wspomnieć bota**, aby wywołać odpowiedź. |
