---
url: /de/start/windows.md
---

# x-cmd unter Windows installieren und nutzen

🎯 Dieses Dokument beschreibt, wie du `x-cmd` in den Umgebungen `WSL`, `Git-Bash`, `Cygwin` und `Mingw` unter Windows installierst und nutzt.

## x-cmd installieren

:::::ol
::::li Methode 1: Installation per Shell-Skript (für Nutzer der Kommandozeile)
Geeignet für WSL, Git-Bash (Git-For-Windows), Cygwin und MinGw. Die Installationsmethode ist dieselbe wie bei der [Installation unter Linux](/de/start/linux.md):

::: code-group

```bash [curl]
eval "$(curl https://get.x-cmd.com)"
```

```bash [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

:::tip
- `x-cmd` läuft auf `WSL1`, die Entwicklung von `WSL1` steht aber still und das PKG-System ist nicht auf `WSL1` abgestimmt. Empfohlen wird `WSL2`
- `x-cmd` ist für `Git-Bash` leistungsoptimiert, durch seine Mechanik gibt es im Vergleich zu `WSL2` aber weiterhin noch Leistungsunterschiede
:::
::::

::::li Methode 2: Installation per `x-cmd.bat` (für Einsteiger in die Kommandozeile)
[`x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat) ist ein Batch-Skript, das eigens für Windows-Nutzer vorbereitet wurde und keine Administratorrechte braucht:

1. [`x-cmd.bat` herunterladen](https://get.x-cmd.com/x-cmd.bat)
2. Doppelklicken und warten, bis die Installation abgeschlossen ist. Die Kommandozeile öffnet sich nach der Installation automatisch
3. Nach der ersten Installation lässt sich `x-cmd.bat` als Schnellstarter nutzen. Am besten legst du es auf den Desktop

<video id="video" controls preload>
  <source id="mp4" src="/image/start/x-bat-install.mp4" type="video/mp4">
</video>

:::info Zur Windows-SmartScreen-Warnung
- Windows SmartScreen blockiert Inhalte aus unbekannten Quellen, das ist ein Sicherheitsmechanismus
- Das von der offiziellen x-cmd-Website (HTTPS) geladene `x-cmd.bat` hat seinen Open-Source-Code auf [GitHub](https://github.com/x-cmd/get/blob/main/x-cmd.bat)
- Wir streben eine Windows-SmartScreen-Zertifizierung an. Bis dahin musst du die Blockierung manuell erlauben
:::
::::

::::li Methode 3: Installation per PowerShell-Skript (für PowerShell-Nutzer)
```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

Dieses Skript lädt automatisch `x-cmd.bat` herunter, führt die Installation aus und richtet `x pwsh --setup` ein.

:::warning Ausführungsrichtlinie
- Für die Ausführung von PowerShell-Skripten musst du eventuell die Ausführungsrichtlinie anpassen:
- Aktuelle Richtlinie ansehen: `Get-ExecutionPolicy -List`
- Richtlinie so ändern, dass Skripte laufen dürfen: [`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
- Referenz: [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4), [Set-ExecutionPolicy Dokumentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
:::
::::
:::::

## Häufige Installationsprobleme

### Keine Installationsberechtigung

Wenn du Windows PowerShell nutzt, kannst du während der Installation auf Berechtigungsprobleme bei der Installation von Git for Windows stoßen:

1. Lade das passende Installationspaket für deine Architektur von der [GitBash-Releases-Seite](https://github.com/git-for-windows/git/releases/) (z. B. Git-${version}-64-bit.tar.bz2) und entpacke es
2. Führe `bash.exe` im Verzeichnis `bin` aus
3. Führe `eval "$(curl https://get.x-cmd.com)"` im geöffneten Terminal aus, um die Installation abzuschließen

## x-cmd nutzen

### In einer POSIX-Shell (Bash, Zsh)

Nach erfolgreicher Installation lies gerne den [Einsteigerguide](/de/start/get-started.md) ~ Dieser Guide hilft dir, die Kernfunktionen von x-cmd schnell zu beherrschen.

### In einer Nicht-POSIX-Shell (Fish, Elvish, Nushell, Xonsh)

Nach erfolgreicher Installation führst du den passenden Befehl aus, damit x-cmd beim Öffnen der Ziel-Shell automatisch geladen wird:

```bash
x fish --setup
```

Dieser Befehl fügt der Konfigurationsdatei von Fish eine Zeile Code hinzu, die x-cmd lädt.

Weitere Dokumentation zu Nicht-POSIX-Shells:
- [fish](/de/start/fish.md)
- [elvish](/de/start/elvish.md)
- [nushell](/de/start/nushell.md)
- [xonsh](/de/start/xonsh.md)
- [tcsh](/de/start/tcsh.md)

## Verbesserung des Paketmanagers unter Windows

x-cmd stellt die folgenden Module bereit, um das Erlebnis mit dem Paketmanager zu verbessern:

::::ul
:::li [x scoop](/de/mod/scoop.md)
Ein quelloffener Werkzeugverwalter, den die scoop-Community unterstützt; bietet schnelle Softwaresuche und Funktionen zur Proxy- und Spiegel-Konfiguration.
:::
:::li [x choco](/de/mod/choco.md)
Ein etablierter Software-Werkzeugverwalter für Windows.
:::
:::li [x winget](/de/mod/winget.md)
Ein von Microsoft offiziell bereitgestellter Software-Werkzeugverwalter; bietet schnelle Softwaresuche und Funktionen zur Proxy- und Spiegel-Konfiguration.
:::
::::

## Verbesserte Nutzungserfahrung unter WSL2

### Bessere Integration mit Windows in der WSL-Umgebung

- Wird WSL erkannt, nutzt das Verhalten von Desktop-Anwendungen die Windows-GUI-Apps: `x open <file|url>`, `x browse <file|url>` öffnen den Standardbrowser von Windows
- Das [pwsh-Modul](/de/mod/pwsh.md) nutzt PowerShell, um Informationen über den Host abzurufen und zu verwalten

### Die Befehle wslx und wslr

Seit v0.5.10 gibt es die Befehle `wslx` und `wslr` sowie das [wsl-Modul](/de/mod/wsl.md), um die Arbeit mit WSL zu erleichtern:

```bash
# x ls in der wsl-Umgebung ausführen
wslx ls

# jq in der wsl-Umgebung ausführen, wslr lädt den binpath im Standard-Benutzerbereich von wsl
wslr jq
```

## FAQ

:::details [x-cmd bei eingeschränkter Softwareinstallation installieren](#no-installation-permission) {open}
Wenn du bei der x-cmd-Installation auf Einschränkungen bei der Installation von git for windows stößt, findest du die Lösung im Abschnitt "Keine Installationsberechtigung".
:::

:::details Warum unterstützt x-cmd Busybox-For-Windows nicht? {open}
x-cmd läuft derzeit nicht direkt auf **Busybox-For-Windows**:
- `busybox for windows` emuliert einige Systemdateien nicht
- Kompatibilität würde zu einem übermäßig komplexen internen Aufbau führen und die Qualität der Umsetzung verschlechtern
- Angesichts der realen Nutzungsszenarien und der zunehmenden Verbreitung von WSL2 wird diese technische Richtung vorübergehend nicht weiterverfolgt
:::

:::details Optimierungsbemühungen von x-cmd unter Windows {open}
1. Trotz der Performance-Probleme von Git-Bash hat x-cmd das Theme und andere Module angepasst, damit die Nutzungserfahrung stimmt
2. WSL2 bietet eine annähernd perfekte Linux-Erfahrung, und x-cmd arbeitet darauf effizient
3. Für Windows-Nutzer gibt es Module wie [pwsh](/de/mod/pwsh.md), [scoop](/de/mod/scoop.md), [winget](/de/mod/winget.md) und [choco](/de/mod/choco.md)
:::
