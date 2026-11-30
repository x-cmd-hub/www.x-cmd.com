---
url: /de/start/alacritty.md
---

# Alacritty - Ein schneller, plattformübergreifender OpenGL-Terminal-Emulator

**Alacritty** ist ein Terminal-Emulator, der auf Performance ausgelegt ist und wegen seiner **minimalistischen Gestaltung, seiner außergewöhnlichen Geschwindigkeit** und seiner **plattformübergreifenden Kompatibilität** unter Entwicklern weit verbreitet ist. Er ist in Rust geschrieben und nutzt OpenGL für GPU-beschleunigtes Rendern, sodass selbst bei textintensiven Szenarien flüssiges Scrollen und reaktionsschnelle Eingaben erhalten bleiben.

Anders als viele Terminals, die komplexe Funktionen wie Tabs, Remote-Verbindungen und Mehrbereichslayouts integrieren, konzentriert sich Alacritty darauf, **eine Sache gut zu machen**: ein **schnelles, stabiles und optisch ansprechendes Terminal-Erlebnis** zu bieten. Wenn du ein Kommandozeilen-Enthusiast, Systemadministrator oder Programmierer bist und ein schlankes, hocheffizientes Terminal-Werkzeug suchst, ist Alacritty eine ideale Wahl.

![alacritty.bat](/de/image/start/alacritty.bat.webp)

## Installation

Alacritty unterstützt die gängigen Plattformen. Nutzer können je nach Bedarf zwischen offiziellen fertigen Paketen und einem Build aus dem Quellcode wählen.

::::ul
:::li Windows
Es stehen zwei Installationsmethoden zur Verfügung:

- **[Installer (.msi)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-installer.msi](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-installer.msi) — Klicken, um automatisch zu installieren und einen Verknüpfungseintrag im Startmenü anzulegen
- **[Portable (.exe)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-portable.exe](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-portable.exe) — Ideal, um es von einem USB-Stick oder in Umgebungen ohne Installation zu starten
:::

:::li Linux
Alacritty liefert nicht für alle Distributionen fertige Pakete, lässt sich aber leicht aus dem Quellcode bauen:

1. Abhängigkeiten installieren (am Beispiel von Ubuntu):
   ```bash
   sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```

2. Rust-Toolchain installieren:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup override set stable
   rustup update stable
   ```

3. Quellcode klonen und kompilieren:
   ```bash
   git clone https://github.com/alacritty/alacritty.git
   cd alacritty
   cargo build --release
   ```

Die kompilierte Binärdatei liegt unter `target/release/alacritty`.

👉 Die vollständigen Installationsanleitungen findest du im [Linux-Installationsleitfaden](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)
:::

:::li macOS
Ein offizielles `.dmg`-Paket ist verfügbar: [Alacritty-v0.15.1.dmg](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1.dmg)

Nach dem Download doppelklickst du darauf und ziehst **Alacritty** in den Applications-Ordner, damit die Installation abgeschlossen ist.

Oder installiere es über Homebrew:
```bash
brew install --cask alacritty
```
:::
::::

## Konfiguration

Alacritty nutzt für die Konfigurationsdateien das TOML-Format, das klar, lesbar und leicht zu ändern ist. Über die Konfigurationsdatei kannst du Schriftstile, Farbschemata, Tastenbelegungen, Cursor-Stile, Fensterverhalten und andere Details frei anpassen.

::::ul
:::li Speicherort der Konfigurationsdatei
- Linux/macOS: `~/.config/alacritty/alacritty.toml`
- Windows: `%APPDATA%\alacritty\alacritty.toml`

Wird beim ersten Start keine Konfigurationsdatei gefunden, verwendet Alacritty die eingebauten Standardwerte.
:::

:::li Beispiel für die Schriftkonfiguration
Konfiguriere Alacritty so, dass es `FiraCode Nerd Font` in Größe 14 verwendet:

```toml
[font]
normal.family = "FiraCode Nerd Font"
size = 14.0
```

Ausführlichere Dokumentation zur Konfiguration findest du im [offiziellen Config-Handbuch](https://alacritty.org/config-alacritty.html)
:::

:::li Nutzung mit X-CMD
Nachdem du die Schrift konfiguriert hast, wechselst du mit dem `theme`-Modul von `x-cmd` per Befehl den Theme-Stil:

```bash
x theme --app
```

![alacritty.theme.1](/de/image/start/alacritty.theme.1.webp)

Du kannst auch die in `x-cmd` integrierten Drittanbieter-Werkzeuge zur Verschönerung nutzen, etwa [Oh My Posh](/de/mod/ohmyposh.md) und [Starship](/de/mod/starship.md):

![alacritty.theme.2](/de/image/start/alacritty.theme.2.webp)
:::
::::

## Projekt-Ressourcen

- GitHub-Repository: [github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)
- Repository für Farbschemata: [alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
