---
url: /pl/start/powershell.md
---

<h1 class="visually-hidden">PowerShell</h1>

## Przegląd

[PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4) to wieloplatformowe środowisko interfejsu wiersza poleceń i języka skryptowego firmy Microsoft. Początkowo zaprojektowany do administracji systemem, rozwinął się w narzędzie ogólnego przeznaczenia obsługujące Windows, macOS i Linux. Ten artykuł opisuje, jak zintegrować x-cmd z PowerShellem na platformie Windows.

## Instalowanie x-cmd

Obecnie korzystanie z x-cmd w `PowerShell` wymaga wywoływania przez `Git-Bash`. Upewnij się, że Git Bash jest zainstalowany w systemie, a x-cmd poprawnie zainstalowany w środowisku Git Basha.

::::ol
:::li Metoda 1: instalacja jednym poleceniem (zalecana)
Wykonaj poniższe polecenie PowerShell, a x-cmd automatycznie się pobierze, zainstaluje i skonfiguruje:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

To polecenie automatycznie pobierze Git Bash i x-cmd w razie potrzeby oraz wykona `x pwsh --setup`, kończąc konfigurację.
:::

:::li Metoda 2: ręczna konfiguracja przez Git Bash
Wykonaj w Git Bashie:

```bash
x pwsh --setup
```
:::
::::

:::info Ważne: zasada wykonywania PowerShell
Domyślna zasada wykonywania w PowerShellu może wynosić Restricted, co nie pozwala uruchamiać żadnych skryptów (w tym plików konfiguracyjnych) i uniemożliwia prawidłowe działanie x-cmd.

Użyj `Get-ExecutionPolicy -List`, aby sprawdzić bieżącą zasadę wykonywania. Zalecamy użycie `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`, aby ustawić zasadę pozwalającą uruchamiać skrypty z zaufanych źródeł.

Więcej informacji znajdziesz w [dokumentacji zasad wykonywania PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4) oraz [dokumentacji Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.4).
:::

## Dostosowywanie motywów

Choć [motyw x-cmd](/pl/mod/theme.md) obsługuje wyłącznie shelle POSIX, w PowerShellu możesz uzyskać efektowne efekty wizualne dzięki [Oh My Posh](https://ohmyposh.dev/) i [starship](https://starship.rs):

```bash
x starship
```

```bash
x ohmyposh
```

Moduły [ohmyposh](/pl/mod/ohmyposh.md) i [starship](/pl/mod/starship.md) w x-cmd udostępniają podgląd motywów i zunifikowane polecenia sterowania. Po instalacji i aktywacji motyw wczytuje się automatycznie przy starcie PowerShella, bez dodatkowej konfiguracji.

## Jak działa `x pwsh --setup`

`x pwsh --setup` dodaje do profilu PowerShella następujący kod:

```powershell
if (Test-Path "$Home\.x-cmd.root\local\data\pwsh\_index.ps1") { Set-ExecutionPolicy Bypass -Scope Process; . "$Home\.x-cmd.root\local\data\pwsh\_index.ps1" };  # boot up x-cmd.
```

Ten kod automatycznie wczytuje plik `_index.ps1` przy starcie PowerShella. Szczegóły znajdziesz w [kodzie `x pwsh setup`](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/__setup#L4) oraz [źródle x-cmd](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/rc/_index.ps1).

:::info
`Set-ExecutionPolicy Bypass -Scope Process` ustawia poziom uprawnień bieżącego procesu na `Bypass`, dzięki czemu skrypty wykonują się bez problemów.
:::

## Najczęściej zadawane pytania

:::details Zalecenie dotyczące konfiguracji {open}
Jeśli instalujesz przez x-cmd inne narzędzia (takie jak fzf czy asdf), zgodnie z ich wymaganiami może być potrzebna dodatkowa konfiguracja w pliku profilu. Zalecamy dodać własny kod konfiguracyjny **po** kodzie startowym x-cmd.
:::

:::details Używanie poleceń @ {open}
Ze względu na specjalne znaczenie `@` w PowerShellu niektóre polecenia x-cmd (takie jak `@gpt`, `@gemini`) zostały zmienione na `a:gpt`, `a:gemini` w środowisku PowerShell.
:::

Jeśli masz jakiekolwiek pytania, śmiało [przekaż informację zwrotną](/pl/start/community.md) w [repozytorium źródłowym x-cmd](https://github.com/x-cmd/x-cmd).
