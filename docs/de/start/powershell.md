---
url: /de/start/powershell.md
---

<h1 class="visually-hidden">PowerShell</h1>

## Überblick

[PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4) ist die plattformübergreifende Kommandozeilenschnittstelle und Skriptsprachenumgebung von Microsoft. Ursprünglich für die Systemadministration entworfen, ist sie inzwischen ein Universalwerkzeug, das Windows, macOS und Linux unterstützt. Dieser Artikel beschreibt, wie du x-cmd unter Windows in PowerShell integrierst.

## x-cmd installieren

Aktuell erfordert der Einsatz von x-cmd in `PowerShell` einen Umweg über `Git-Bash`. Stelle sicher, dass Git Bash auf deinem System installiert ist und x-cmd in der Git-Bash-Umgebung korrekt installiert wurde.

::::ol
:::li Methode 1: Installation mit einem Einzeiler (empfohlen)
Führe den folgenden PowerShell-Befehl aus, dann lädt, installiert und konfiguriert x-cmd sich automatisch:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

Dieser Befehl lädt Git Bash und x-cmd bei Bedarf automatisch herunter und führt `x pwsh --setup` aus, um die Konfiguration abzuschließen.
:::

:::li Methode 2: Manuelle Konfiguration über Git Bash
Führe in Git Bash aus:

```bash
x pwsh --setup
```
:::
::::

:::info Wichtig: PowerShell-Ausführungsrichtlinie
Die Standard-Ausführungsrichtlinie von PowerShell ist möglicherweise Restricted. Dann ist das Ausführen beliebiger Skripte (auch von Konfigurationsdateien) nicht erlaubt und x-cmd funktioniert nicht richtig.

Prüfe die aktuelle Ausführungsrichtlinie mit `Get-ExecutionPolicy -List`. Empfohlen ist `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`, damit Skripte aus vertrauenswürdigen Quellen ausgeführt werden dürfen.

Weitere Informationen findest du unter [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4) und [Set-ExecutionPolicy-Dokumentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.4).
:::

## Theme-Anpassung

Obwohl [x-cmd theme](/de/mod/theme.md) nur POSIX-Shells unterstützt, kannst du in PowerShell über [Oh My Posh](https://ohmyposh.dev/) und [starship](https://starship.rs) beeindruckende optische Effekte erzielen:

```bash
x starship
```

```bash
x ohmyposh
```

Die Module [ohmyposh](/de/mod/ohmyposh.md) und [starship](/de/mod/starship.md) von x-cmd bieten Theme-Vorschauen und einheitliche Steuerbefehle. Nach der Installation und Aktivierung lädt sich das Theme beim Start von PowerShell automatisch, weitere Konfiguration ist nicht nötig.

## Wie `x pwsh --setup` funktioniert

`x pwsh --setup` fügt dem PowerShell-Profil Folgendes hinzu:

```powershell
if (Test-Path "$Home\.x-cmd.root\local\data\pwsh\_index.ps1") { Set-ExecutionPolicy Bypass -Scope Process; . "$Home\.x-cmd.root\local\data\pwsh\_index.ps1" };  # x-cmd starten.
```

Dieser Code lädt die Datei `_index.ps1` beim Start von PowerShell automatisch. Details findest du im [`x pwsh setup`-Code](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/__setup#L4) und im [x-cmd-Quellcode](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/rc/_index.ps1).

:::info
`Set-ExecutionPolicy Bypass -Scope Process` setzt die Berechtigungsstufe des aktuellen Prozesses auf `Bypass`, damit Skripte reibungslos ausgeführt werden.
:::

## FAQ

:::details Konfigurationsempfehlung {open}
Wenn du andere Werkzeuge über x-cmd installierst (etwa fzf oder asdf), ist je nach Anforderungen dieser Werkzeuge möglicherweise zusätzliche Konfiguration in der Profildatei nötig. Es empfiehlt sich, eigenen Konfigurationscode **nach** dem x-cmd-Startcode einzufügen.
:::

:::details @-Befehle verwenden {open}
Da `@` in PowerShell eine besondere Bedeutung hat, wurden einige x-cmd-Befehle (etwa `@gpt`, `@gemini`) in der PowerShell-Umgebung zu `a:gpt`, `a:gemini` geändert.
:::

Bei Fragen kannst du gern [Feedback geben](/de/start/community.md) im [x-cmd-Quellrepository](https://github.com/x-cmd/x-cmd).
