---
url: /pl/mod/claw/cookbook-2.md
---

# Podłączenie Agenta AI do Feishu

Przy integracji AI z Feishu wielu deweloperów napotyka typowy problem: istniejące rozwiązania (takie jak openclaw) często wymagają związania z ich wbudowanym silnikiem Agenta, aby przetwarzać wiadomości. Ale jeśli Twój przepływ pracy opiera się głównie na lokalnych silnikach takich jak Claude Code, Cursor czy Codex, takie wymuszone powiązanie staje się ograniczeniem.

Zestaw narzędzi `x claw` + `x feishu` dostarczony przez **`x-cmd`** rozwiązuje ten problem: to Ty decydujesz, jak odbierać wiadomości z Feishu i który silnik AI (Claude / Codex / Kimi / Gemini) je przetwarza — **masz pełną kontrolę**.

## Podłączenie do czatu prywatnego Feishu

Poniższe kroki integrują Agenta AI z czatem prywatnym Feishu, zamieniając Agenta w Twojego osobistego asystenta AI — rozmawiaj z nim bezpośrednio w Feishu i miej go pod ręką o każdej porze.

### Krok 1: Zaloguj się do Feishu i skonfiguruj bota

Uruchom poniższe polecenie i zeskanuj kod QR, aby zalogować się do Feishu:

```bash
x feishu login
```

<img src="/image/mod/claw.2_1.webp" alt="feishu login" style="max-width: 400px; width: 100%;" />

Po zeskanowaniu kodu QR aplikacją Feishu zostaniesz poproszony o wybór:

- **Wybierz istniejącego bota**: jeśli wcześniej utworzyłeś bota Feishu, możesz wybrać go wprost
- **Utwórz nowego bota**: wybierz tę opcję przy pierwszym użyciu — system automatycznie utworzy bota Feishu

Po udanym logowaniu poświadczenia bota (app_id i app_secret) zostają automatycznie zapisane, a bot wysyła do Ciebie wiadomość, aby uzyskać identyfikator czatu prywatnego (wymagany do uruchomienia usługi nasłuchu czatu prywatnego).

### Krok 2: Skonfiguruj Agenta AI

Uruchom interaktywne polecenie konfigurujące i wybierz narzędzie Agenta, którego chcesz używać:

```bash
x agent init
```

- **Istniejąca konfiguracja**: jeśli wcześniej skonfigurowałeś Claude Code lub Codex, możesz wybrać je wprost z listy
- **Konfiguracja po raz pierwszy**: przy pierwszym użyciu, na przykład dla „Claude Code + Minimax", wystarczy wybrać `claude-minimax` w interfejsie TUI uruchamianym przez x-cmd, wprowadzić API Key i nacisnąć Enter, aby szybko zakończyć konfigurację

### Krok 3: Połącz się z Feishu

Po zakończeniu powyższej konfiguracji uruchom usługę `claw` poniższym poleceniem, aby połączyć wiadomości z Feishu z wybranym Agentem AI:

```bash
x claw start --feishu
```

Po udanym połączeniu możesz rozmawiać z nim bezpośrednio w oknie czatu prywatnego Feishu, czyniąc go osobistym asystentem do codziennych zadań.

## FAQ

### P: Dlaczego AI czasem odpowiada wolno?

To dlatego, że x feishu stosuje mechanizm **Adaptive Polling**. Aby uniknąć osiągania limitów API Feishu i zoptymalizować wykorzystanie zasobów, x feishu dynamicznie dostosowuje interwał odpytywania wiadomości na podstawie ostatniej aktywności każdej grupy:

| Aktywność grupy | Czas od ostatniej wiadomości | Interwał odpytywania |
| --- | --- | --- |
| Aktywna | W ciągu 1 minuty | 2 sekundy |
| Normalna | W ciągu 5 minut | 10 sekund |
| Nieaktywna | Ponad 5 minut | 30 sekund |
