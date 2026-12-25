---
url: /pl/start/windows.md
---

# Instalowanie i używanie x-cmd w systemach Windows

🎯 Ten dokument opisuje, jak zainstalować i używać `x-cmd` w środowiskach `WSL`, `Git-Bash`, `Cygwin` i `Mingw` w systemach Windows.

## Instalowanie x-cmd

:::::ol
::::li Metoda 1: instalacja skryptem shella (dla użytkowników wiersza poleceń)
Odpowiednia dla środowisk WSL, Git-Bash (Git-For-Windows), Cygwin i MinGw. Metoda instalacji jest taka sama jak w przypadku [instalacji w Linux](/pl/start/linux.md):

::: code-group

```bash [curl]
eval "$(curl https://get.x-cmd.com)"
```

```bash [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

:::tip
- `x-cmd` działa na `WSL1`, ale rozwój `WSL1` zatrzymał się, a system PKG nie jest dla `WSL1` dostosowany. Zalecamy korzystanie z `WSL2`
- `x-cmd` ma optymalizacje wydajnościowe dla `Git-Bash`, ale ze względu na jego mechanizmy nadal występuje pewna różnica w wydajności w porównaniu z `WSL2`
:::
::::

::::li Metoda 2: instalacja skryptem `x-cmd.bat` (dla początkujących użytkowników wiersza poleceń)
[`x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat) to skrypt wsadowy przygotowany specjalnie dla użytkowników Windows, który nie wymaga uprawnień administratora:

1. [Pobierz `x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat)
2. Uruchom podwójnym kliknięciem i zaczekaj na zakończenie instalacji. Interfejs wiersza poleceń otworzy się automatycznie po instalacji
3. Po pierwszej instalacji `x-cmd.bat` może służyć jako szybki launcher. Zalecamy umieścić go na pulpicie

<video id="video" controls preload>
  <source id="mp4" src="/image/start/x-bat-install.mp4" type="video/mp4">
</video>

:::info O ostrzeżeniu SmartScreen w Windows
- Windows SmartScreen blokuje zawartość z nieznanych źródeł — to mechanizm bezpieczeństwa
- Plik `x-cmd.bat` pobrany z oficjalnej strony x-cmd (HTTPS) ma kod open source hostowany na [GitHubie](https://github.com/x-cmd/get/blob/main/x-cmd.bat)
- Staramy się uzyskać certyfikat SmartScreen w Windows. Obecnie blokadę trzeba obejść ręcznie, zezwalając na uruchomienie
:::
::::

::::li Metoda 3: instalacja skryptem PowerShell (dla użytkowników PowerShell)
```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

Ten skrypt automatycznie pobierze `x-cmd.bat`, wykona instalację i skonfiguruje `x pwsh --setup`.

:::warning Zasada wykonywania
- Aby wykonywać skrypty PowerShell, może być konieczna zmiana zasady wykonywania:
- Sprawdź bieżącą zasadę: `Get-ExecutionPolicy -List`
- Zmień zasadę, aby zezwolić na wykonywanie skryptów: [`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
- Dokumentacja: [zasady wykonywania PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4), [dokumentacja Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
:::
::::
:::::

## Typowe problemy z instalacją

### Brak uprawnień do instalacji

Jeśli jesteś użytkownikiem PowerShell w Windows, podczas instalacji możesz napotkać ograniczenia uprawnień przy instalacji Git for Windows:

1. Pobierz pakiet instalacyjny dla odpowiedniej architektury ze [strony wydań gitbash](https://github.com/git-for-windows/git/releases/) (np. Git-${version}-64-bit.tar.bz2) i rozpakuj go
2. Uruchom `bash.exe` w katalogu `bin`
3. W otwartym terminalu uruchom `eval "$(curl https://get.x-cmd.com)"`, aby zakończyć instalację

## Używanie x-cmd

### W POSIX Shell (Bash, Zsh)

Po udanej instalacji zapraszamy do lektury [Przewodnika szybkiego startu](/pl/start/get-started.md) ~ Ten przewodnik pomoże Ci szybko opanować podstawowe możliwości x-cmd.

### W shellowie nieposixowym (Fish, Elvish, Nushell, Xonsh)

Po udanej instalacji uruchom odpowiednie polecenie, aby x-cmd ładował się automatycznie przy otwieraniu docelowego shella:

```bash
x fish --setup
```

To polecenie doda wiersz kodu ładującego x-cmd do pliku konfiguracyjnego Fish.

Więcej dokumentacji o shellowach nieposixowych:
- [fish](/pl/start/fish.md)
- [elvish](/pl/start/elvish.md)
- [nushell](/pl/start/nushell.md)
- [xonsh](/pl/start/xonsh.md)
- [tcsh](/pl/start/tcsh.md)

## Rozbudowa menedżerów pakietów w Windows

x-cmd udostępnia następujące moduły, aby poprawić wrażenia z pracy z menedżerami pakietów:

::::ul
:::li [x scoop](/pl/mod/scoop.md)
Otwartoźródłowy menedżer narzędzi wspierany przez społeczność scoop; zapewnia szybkie wyszukiwanie oprogramowania oraz konfigurację proxy i mirror.
:::
:::li [x choco](/pl/mod/choco.md)
Doświadczony menedżer narzędzi oprogramowania dla Windows.
:::
:::li [x winget](/pl/mod/winget.md)
Oficjalnie udostępniany przez Microsoft menedżer narzędzi oprogramowania; zapewnia szybkie wyszukiwanie oprogramowania oraz konfigurację proxy i mirror.
:::
::::

## Poprawa środowiska użytkowania w WSL2

### Lepsza interakcja z Windows w środowisku WSL

- Jeśli wykryto WSL, uruchamianie aplikacji graficznych wykorzysta aplikacje GUI z Windows: `x open <file|url>` i `x browse <file|url>` otworzą domyślną przeglądarkę Windows
- [Moduł pwsh](/pl/mod/pwsh.md) używa PowerShell do pobierania i zarządzania informacjami o hoście

### Polecenia wslx i wslr

Od wersji v0.5.10 dostępne są polecenia `wslx` i `wslr` oraz [moduł wsl](/pl/mod/wsl.md), aby poprawić pracę w WSL:

```bash
# Uruchom x ls w środowisku wsl
wslx ls

# Uruchom jq w środowisku wsl; wslr wczytuje binpath z domyślnej przestrzeni użytkownika wsl
wslr jq
```

## Najczęściej zadawane pytania

:::details [Instalowanie x-cmd przy ograniczonej instalacji oprogramowania](#no-installation-permission) {open}
Jeśli podczas instalacji x-cmd napotkasz ograniczenia instalacji git for windows, zajrzyj do rozwiązania w sekcji „Brak uprawnień do instalacji".
:::

:::details Dlaczego x-cmd nie obsługuje Busybox-For-Windows? {open}
Obecnie x-cmd nie może działać bezpośrednio na **Busybox-For-Windows**:
- `busybox for windows` nie emuluje niektórych plików systemowych
- Kompatybilność wymagałaby nadmiernie złożonego projektu wewnętrznego i obniżyła jakość pracy inżynierskiej
- Biorąc pod uwagę rzeczywiste scenariusze użytkowania i rosnącą popularność WSL2, pracy w tym kierunku technicznym na razie nie kontynuujemy
:::

:::details Działania optymalizacyjne x-cmd w Windows {open}
1. Mimo problemów z wydajnością Git-Basha x-cmd wprowadził dostosowania w module theme i innych modułach, aby zapewnić komfort użytkownika
2. WSL2 daje niemal idealne doświadczenie z Linuksem, a x-cmd działa na nim wydajnie
3. Użytkownicy Windows dostają moduły takie jak [pwsh](/pl/mod/pwsh.md), [scoop](/pl/mod/scoop.md), [winget](/pl/mod/winget.md) i [choco](/pl/mod/choco.md)
:::
