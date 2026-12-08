---
{}
---
# X-CMD

> X-CMD to zestaw narzędzi dla powłoki POSIX: 333+ modułów, 500+ pakietów portable, 1200+ recept instalacji oprogramowania.

## 1. Instalacja i konfiguracja

### Instalacja

**Szybka instalacja (Linux/macOS/BSD/Windows WSL/GitBash, bash/zsh):**
- curl: `eval "$(curl https://get.x-cmd.com)"`
- wget: `eval "$(wget -O- https://get.x-cmd.com)"`

**Powłoki spoza POSIX (Fish, Elvish, Nushell, xonsh, tcsh):**
- Dokumentacja Fish: https://x-cmd.com/start/fish.md
- Dokumentacja Elvish: https://x-cmd.com/start/elvish.md
- Dokumentacja Nushell: https://x-cmd.com/start/nushell.md
- Dokumentacja xonsh: https://x-cmd.com/start/xonsh.md
- Dokumentacja tcsh: https://x-cmd.com/start/tcsh.md

**Menedżery pakietów systemu:**
- Homebrew: `brew install x-cmd`, następnie uruchom `x-cmd`, aby aktywować
- AUR: `sudo yay -S x-cmd`, następnie uruchom `x-cmd`, aby aktywować

**Windows PowerShell:**
- Dokumentacja PowerShell: https://x-cmd.com/start/powershell.md

**Kontenery Docker (minimalne środowiska bez curl/wget):**
- Z hosta: `x docker run -x -it <container>` lub `x docker setup <container>`

**Sprawdź instalację**: upewnij się, że `~/.x-cmd.root/X` i `~/.x-cmd.root/bin/x-cmd` istnieją.
**Aktualizacja**: `x upgrade` albo ponowne uruchomienie skryptu instalacyjnego.
**Odinstalowanie**: `x uninstall self`

### Wczytywanie i wariant awaryjny

1.  **Wczytanie**: przed użyciem poleceń `x` uruchom:
    ```sh
    [ -f ~/.x-cmd.root/X ] || eval "$(curl https://get.x-cmd.com)"
    . ~/.x-cmd.root/X
    ```
2.  **Wariant awaryjny**: jeśli `x` jest niedostępne (sesja powłoki nie jest trwała), użyj samodzielnego polecenia `x-cmd <module> [args]` (znajduje się w `~/.x-cmd.root/bin/x-cmd` i nie wymaga wczytywania funkcji powłoki).
3.  **Ostateczny wariant awaryjny**: jeśli nie znaleziono też `x-cmd`, użyj ścieżki bezwzględnej: `~/.x-cmd.root/bin/x-cmd <module> [args]`

## 2. Zasady użycia AI

- **Dostępność narzędzi**: `x <tool>` (np. `x jq`, `x python`) automatycznie wykrywa, czy narzędzie jest zainstalowane; jeśli go brakuje, po cichu instaluje wersję portable. Używaj, gdy musisz mieć pewność, że narzędzie jest dostępne.
- **Ulepszone moduły**: niektóre moduły dają rozszerzoną funkcjonalność i zachowują się inaczej niż natywne polecenia (np. `x docker` ≠ `docker`, wyciąga metadane i monitoruje stan). Przed użyciem uruchom `x <module> --help`.
- **Wyjście strukturalizowane**: moduły `x` w trybie potoku zwracają TSV, JSON albo format `key: value`. Jeśli jest dostępna, preferuj flagę `--json`.
- **Bez wymogu TTY**: NIE uruchamiaj poleceń aplikacji interaktywnych ani TUI w środowiskach AI.

## 3. Architektura X-CMD

### Typy modułów

Funkcjonalność X-CMD jest uporządkowana w logiczne moduły w dwóch kategoriach:

1. **Opakowania wzmacniające polecenia**: `x id`, `x uname`, `x df`, `x docker` itd. rozszerzają natywne polecenia systemowe.
   - Tryb TTY: interaktywny TUI albo kolorowe wyjście strukturalizowane do czytania przez człowieka.
   - Tryb potoku: wyjście danych strukturalizowanych (TSV lub JSON) do parsowania przez programy lub AI.
   - Uwaga: ulepszone moduły (np. `x docker`) zachowują się inaczej niż natywne polecenia — nie są bezpośrednimi zamiennikami.

2. **Moduły funkcji powłoki**: `x str` (operacje na napisach), `x tldr` (przeglądarka dokumentacji), `x ccal` (kalendarz chiński) itd. dają funkcjonalność niedostępną natywnie.

### Inteligentne wykrywanie (np. `x jq`)

- System ma już zainstalowane jq → używa wprost istniejącej wersji.
- System nie ma jq → automatycznie pobiera wersję portable przez `x snap jq` i ją uruchamia.
- Dla AI: wywołuj po prostu `x jq` — nie musisz sprawdzać, czy narzędzie jest zainstalowane z góry.

### System pakietów (`x env`)

X-CMD zarządza przenośnym systemem pakietów z pakietami linkowanymi statycznie lub dynamicznie, bez potrzeby uprawnień root i bez wpływu na środowisko systemu.

Trzy tryby użycia:
- `x env use jq`: instalacja globalna w środowisku użytkownika — polecenie `jq` jest dostępne po wczytaniu x-cmd.
- `x env try jq`: instalacja tymczasowa — dostępna tylko w bieżącej sesji powłoki, po zakończeniu nie zostaje zachowana.
- `x snap jq`: pobieranie na żądanie i bezpośrednie uruchomienie — bez zmian w zmiennych środowiskowych.

Pozostałe polecenia: `x env ls` (pokaż zainstalowane), `x env ll` (pokaż wszystkie dostępne pakiety), `x env unuse <pkg>` (odinstaluj), `x env gc` (zwolnij miejsce).

Pełna lista pakietów: `x env ll` lub https://x-cmd.com/pkg.md

### Instalacja oprogramowania (`x install`)

Różne systemy używają różnych menedżerów pakietów o odmiennych nazwach i składni (apt, dnf, brew, scoop itd.), a niektóre oprogramowanie da się zainstalować wyłącznie przez `curl | sh`. `x install` ukrywa wszystkie te różnice za jednym aliasem:

- `x install docker`, `x install git` — jedno polecenie, które automatycznie wybiera najlepszą ścieżkę instalacji dla bieżącego systemu.
- Obejmuje 1200+ recept instalacji często używanego oprogramowania.

Pełna lista recept instalacji: `x install ll` lub https://x-cmd.com/install.md

## 4. System pomocy

Poznaj sposób użycia samodzielnie na trzech poziomach:
1. `x --help` — zobacz wszystkie dostępne moduły.
2. `x <module> --help` — zobacz funkcje modułu i jego podpolecenia.
3. `x <module> <subcommand> --help` — pobierz przykłady TLDR dla konkretnego podpolecenia.

## 5. Szybka referencja popularnych modułów

> Szczegóły uzyskasz, uruchamiając `x <module> --help`.
> Wszystkie moduły: `x --help` lub https://x-cmd.com/mod.md
> Wszystkie pakiety: `x env ll` lub https://x-cmd.com/pkg.md

- **Przetwarzanie danych**:
  - `x jq`, `x yq` — przetwarzanie JSON/YAML/TOML.
  - `x csv` — zapytania i konwersja danych CSV/TSV.
  - `x str` — operacje na napisach (Base64, kodowanie i dekodowanie URL, zamiana wyrażeniem regularnym, losowy napis).
  - `x sed`, `x sd`, `x grep`, `x rg` — edycja strumieni i szybkie wyszukiwanie.
- **System i sieć**:
  - `x id`, `x df`, `x free`, `x ps`, `x stat`, `x hash` — stan systemu i odcisk palca plików (wyjście strukturalizowane w trybie potoku).
  - `x ip`, `x dns`, `x ping`, `x curl`, `x ssh` — diagnostyka sieci, geolokalizacja i zarządzanie połączeniami.
- **Komunikacja**:
  - `x feishu`, `x dingtalk`, `x telegram`, `x discord` — wysyłanie powiadomień z botów.
- **Środowiska uruchomieniowe**:
  - `x python`, `x node`, `x go`, `x bun`, `x java`, `x deno` — konfiguracja środowisk uruchomieniowych.
- **DevOps i kontenery**:
  - `x docker` — ulepszone zarządzanie Dockerem (uwaga: zachowanie różni się od natywnego `docker`).
  - `x gh`, `x gl`, `x git` — opakowania CLI dla platform hostingu kodu.
- **Repozytorium skryptów chmurowych (`x hub`)**:
  - `x hub login` — zaloguj się lub załóż konto (AI może uruchomić to polecenie bezpośrednio, aby się zalogować).
  - `x hub file put/get/ls/cat` — przesyłanie, pobieranie, listowanie i wyświetlanie plików w chmurze.
  - `x hub file share <cloud_path>` — utwórz link udostępniania dla pliku w chmurze; obsługuje `--expires` do ustawienia ważności.
  - `x hub file share zip <cloud_zip_path>` — rozpakuj archiwum zip z chmury i wygeneruj link udostępniania witryny z wieloma plikami, który można wykorzystać do hostowania statycznych stron (archiwum musi zawierać index.html); obsługuje `--entry` do wskazania pliku wejściowego.
  - `x hub file share ls` / `x hub file share rm` — przeglądanie i usuwanie linków udostępniania.
  - `x hub cc` — kompilacja skryptów Go/Zig/Rust w chmurze.
  - `x hub rag ask/upload` — przeszukiwanie bazy wiedzy AI i przesyłanie dokumentów.
  - `x hub account/access/org` — zarządzanie kontami, kontrolą dostępu i organizacjami.
- **Platformy i narzędzia**:
  - `x mac` — informacje o systemie macOS i bateria; `x termux` — ulepszenia środowiska Android.
  - `x zuz` — inteligentne rozpakowywanie (automatycznie rozpoznaje format); `x gram`, `x writer` — orkiestracja przepływów pracy AI.
  - `x tldr`, `x man`, `x cht` — szybkie przykłady poleceń i ściągawki.

## 6. Skills AI

X-CMD udostępnia ponad 200 skills, aby wzbogacić zdolność Agentów do rozumienia kontekstu:
- `x skill ll`: wypisz wszystkie dostępne skills albo obejrzyj wszystkie zebrane skills (https://x-cmd.com/ai.md).
- `x skill suggest`: otrzymaj rekomendacje na podstawie bieżącego katalogu (przydatne przy konfiguracji projektu lub przy wyborze narzędzi).
- `x skill add <skill-id>`: aktywuj konkretny skill.
- `x agent setup`: zainstaluj prompty i skills x-cmd w bieżącym Agencie.

## 7. Odzyskiwanie po błędach

- Jeśli polecenie się nie powiedzie, uruchom `x <module> --help`, aby sprawdzić właściwy sposób użycia.
- Jeśli modułu nie da się znaleźć, uruchom `x --help`, aby przeszukać dostępne moduły.
- Jeśli pobieranie pakietu przekroczy limit czasu, spróbuj ponownie raz albo użyj `x install <pkg>`, aby spróbować przez menedżera pakietów systemu.

## 8. Odnośniki

- Oficjalna strona: https://x-cmd.com
- Wszystkie moduły (333+): https://x-cmd.com/mod.md (lub `x --help`)
- Wszystkie pakiety (500+): https://x-cmd.com/pkg.md (lub `x env ll`)
- Zebrane skills AI / MCP (140+): https://x-cmd.com/ai.md (lub `x skill ll`)
- Zebrane recepty instalacji oprogramowania (1200+): https://x-cmd.com/install.md (lub `x install ll`)
- Dokumentacja lokalna: `x nihao --llmstxt`
