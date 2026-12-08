---
url: /pl/mod/notify/cookbook-1.md
---

# Nie tylko powiadomienia — pozwól agentom AI proaktywnie informować cię

Twoje budowanie trwa już godzinami, przeszedłeś do innego okna i zapomniałeś sprawdzić. Agent AI w tle męczył się od kilku minut, a ty nie masz pojęcia, czy skończył — jedno polecenie `x notify` rozwiązuje cały problem.

`x notify` to wieloplatformowe narzędzie do powiadomień pulpitu działające w macOS, Linux oraz Windows / WSL. Automatycznie rozpoznaje twój system i wywołuje odpowiedni natywny backend powiadomień (osascript / notify-send / PowerShell), wyświetlając alert systemowy w każdym scenariuszu.

Ale jego prawdziwa wartość wykracza dalej — **pozwala agentom AI samodzielnie powiadamiać cię o zakończeniu zadań** — i właśnie na tym polega sens `x notify`.

## Szybki start

### Wyślij podstawowe powiadomienie

Po prostu przekaż treść powiadomienia. Tytuł domyślnie ma wartość `X-CMD Notify`:

```bash
x notify "kompilacja ukończona"
```

### Dostosuj tytuł powiadomienia

Użyj `--title` (lub `-t`), aby ustawić tytuł, dzięki któremu od razu rozpoznasz powiadomienie:

```bash
x notify --title "Build" "kompilacja ukończona"
```

### Użyj własnej ikony

W Linux i Windows możesz wskazać ścieżkę do ikony za pomocą `--icon` (lub `-i`):

```bash
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "zadanie ukończone"
```

## Pozwól agentom AI wysyłać powiadomienia

Gdy agent AI wykonuje długie zadanie, nie możesz przecież cały czas wpatrywać się w terminal. Agent kończy pracę w ciszy — bez pętli informacyjnej — chyba że sam zapytasz. `x notify` wypełnia tę lukę: pozwól agentowi wyświetlić powiadomienie systemowe po zakończeniu, widoczne niezależnie od tego, w którym oknie akurat jesteś.

Każdy agent AI z dostępem do wykonywania poleceń shella (OpenClaw, Claude Code, Cursor, Windsurf itd.) może wywołać `x notify` bezpośrednio — bez żadnej dodatkowej konfiguracji.

### OpenClaw

Dodaj wywołanie powiadomienia na końcu definicji skilla OpenClaw, aby otrzymywać automatyczne alerty po zakończeniu zadań:

```text
Po zakończeniu wszystkich kroków uruchom następujące polecenie, aby wysłać powiadomienie:
x notify --title "OpenClaw" "Zadanie {task_name} ukończone"
```

### Claude Code

Claude Code ma dostęp do narzędzia shell — po prostu powiedz mu to w rozmowie:

```text
Wygeneruj cotygodniowy raport projektu i powiadom mnie za pomocą x notify, gdy skończysz
```

Claude Code automatycznie uruchomi `x notify --title "X-CMD Notify" "Cotygodniowy raport gotowy"` na końcu zadania.

Jeśli chcesz więcej automatyzacji, możesz opisać reguły hooków w `CLAUDE.md`, aby Claude Code wysyłał powiadomienia domyślnie po każdym długim zadaniu. Logikę powiadomień możesz też wbudować bezpośrednio w definicje `/skill`.

## Najczęściej zadawane pytania

### Q: Dlaczego `--icon` nie działa w macOS?

Polecenie `osascript display notification` w macOS nie obsługuje parametrów własnej ikony. Parametr `--icon` jest w macOS po cichu ignorowany. Ta flaga działa tylko w Linux (notify-send) i Windows (PowerShell).

### Q: Brak `notify-send` w Linux?

`notify-send` jest częścią pakietu `libnotify`. Zainstaluj go zgodnie ze swoją dystrybucją:

- Ubuntu/Debian: `sudo apt install libnotify-bin`
- Fedora: `sudo dnf install libnotify`
- Arch: `sudo pacman -S libnotify`

### Q: Jak sprawić, by agenci AI (OpenClaw / Claude Code) wysyłali powiadomienia?

Wpisz polecenia `x notify` bezpośrednio do promptu Agenta lub definicji skill. Gdy Agent ma dostęp do narzędzia shell, automatycznie wywoła powiadomienie. Typowe warianty:

```bash
# Wariant łańcuuchowy
x claude -p "długie zadanie" && x notify --title "Agent" "gotowe"

# Wariant w treści promptu
Po zakończeniu zadania uruchom x notify --title "Zadanie agenta" "Zadanie ukończone"
```

### Q: A co ze znakami specjalnymi w wiadomościach (cudzysłowami i odwrotnymi ukośnikami)?

Nie musisz się tym martwić. `x notify` automatycznie escapuje cudzysłowy i odwrotne ukośniki w `msg` i `title`, aby dopasować się do interfejsu powiadomień każdej platformy. Po prostu przekaż surową treść — nie trzeba nic obsługiwać ręcznie.

### Q: Czy działa pod Windows WSL?

Tak. `x notify` wysyła natywne powiadomienia Windows przez PowerShell w WSL — działa od razu, bez dodatkowej konfiguracji.
