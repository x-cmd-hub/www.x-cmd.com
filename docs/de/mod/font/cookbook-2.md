---
url: /de/mod/font/cookbook-2.md
---

# Ein entscheidender Schritt nach der Schriftarten-Installation: Terminalemulatoren und Editoren konfigurieren

**Wichtiger Hinweis:** Eine Schriftart lediglich auf deinem System zu installieren (etwa mit dem Befehl `x font install`) bedeutet nicht automatisch, dass dein Terminalemulator oder Code-Editor sie auch verwendet! Du musst diese Anwendungen manuell konfigurieren, damit sie deine neu installierte Schriftart benutzen – besonders bei Schriften wie Nerd Font, die spezielle Symbole enthalten.

Im Folgenden findest du Beispiele für Konfigurationswege gängiger Terminalemulatoren und Code-Editoren:

## Integriertes Terminal von VS Code

1.  Öffne unten links die Einstellungen.
2.  Tippe in die Suchleiste `terminal.integrated.fontFamily`.
3.  Setze den Wert auf den Namen deiner installierten Nerd Font, zum Beispiel `"FriaCode Nerd Font"`.
4.  Suche anschließend nach `terminal.integrated.fontLigatures` und aktiviere diese Option, um Ligaturen einzuschalten (sofern die Schriftart sie unterstützt).

oder füge einen JSON-Konfigurationseintrag hinzu

```json{2}
{
  "terminal.integrated.fontFamily": "FiraCode Nerd Font"
}
```

## Windows Terminal (Windows)

1.  Öffne die Terminal-Einstellungen mit dem Shortcut <kbd>Ctrl</kbd> + <kbd>,</kbd>.
2.  Wähle 'Defaults' --> Klicke auf 'Appearance' --> Wähle unter 'Font face' die gewünschte Schriftart --> Klicke auf 'Save'.
    ![terminal_font.win](/de/image/start/terminal_font.win.1.webp)
3.  Alternativ wählst du in der linken Navigationsleiste das `Profile`, das du konfigurieren möchtest (etwa `PowerShell`, `CMD`, `WSL`).
4.  Oder du öffnest und bearbeitest die Datei `settings.json` über die Schaltfläche "Open JSON File" unten links in der `Settings`-Oberfläche:
    ```json{4-6}
    {
      "profiles": {
        "defaults": {
          "font": {
              "face": "FiraCode Nerd Font Mono"
          }
        }
      }
    }
    ```

## iTerm2 (macOS)

1.  Öffne die Terminal-Einstellungen mit dem Shortcut <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Navigiere zu `Profiles` -> `Text`.
3.  Suche im Abschnitt `Font` die Schriftart und wähle sie aus.
4.  Wähle aus der Liste deine installierte Nerd Font, zum Beispiel `Fira Code Nerd Font`.
5.  Unterstützt die Schriftart Ligaturen (etwa Fira Code), aktiviere `Use ligatures`, um sie einzuschalten.

![iTerm2-SetupFont](/de/image/mod/font.2_1.webp)

## Terminal.app (macOS)

1.  Öffne die Terminal-Einstellungen mit dem Shortcut <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Wähle 'Profiles' --> Klicke bei Font auf 'Change...' --> Wähle unter 'Font face' die gewünschte Schriftart.
    ![Terminal.app-SetupFont](/de/image/start/terminal_font.darwin.1.webp)

## Warp (plattformübergreifend)

1. Klicke oben rechts auf das Avatarbild -> Wähle 'Settings'.
2. Suche die Einstellung 'font' -> Wähle die passende Schriftart.

![Warp-SetupFont](/de/image/mod/font.2_2.webp)

## Alacritty (plattformübergreifend)

1.  Bearbeite deine Konfigurationsdatei `alacritty.yml` (sie liegt meist unter `~/.config/alacritty/alacritty.yml`).
2.  Suche den Abschnitt `font` und ändere `family` für `normal`, `bold` und `italic` auf den Namen deiner installierten Nerd Font.
    ```yaml
    font:
      normal:
        family: FriaCode Nerd Font # Ersetze durch den Namen deiner installierten Schriftart
        style: Regular
      bold:
        family: FriaCode Nerd Font
        style: Bold
      italic:
        family: FriaCode Nerd Font
        style: Italic
      size: 14.0 # Schriftgröße, nach Bedarf anpassbar
    ```

## Kitty (plattformübergreifend)

1.  Bearbeite deine Konfigurationsdatei `kitty.conf` (sie liegt meist unter `~/.config/kitty/kitty.conf`).
2.  Füge die folgenden Zeilen hinzu oder passe sie an:

    ```properties
    font_family         FriaCode Nerd Font # Ersetze durch den Namen deiner installierten Schriftart
    bold_font           auto
    italic_font         auto
    font_size           14.0 # Schriftgröße, nach Bedarf anpassbar
    disable_ligatures   never # Ligaturen aktivieren
    ```

## Ghostty (plattformübergreifend)

Bearbeite deine Konfigurationsdatei `config` (sie liegt meist unter `~/.config/ghostty/config`)

```properties{1}
font-family = FriaCode Nerd Font
font-style = Medium
font-size = 18
```

## GNOME Terminal (Linux)

1.  Öffne `GNOME Terminal` -> Rechtsklick oder Auswahl in der Navigation -> `Preferences`.
2.  Wähle das `Profile`, das du konfigurieren möchtest.
3.  Aktiviere im Reiter `Text` die Option `Custom font`.
4.  Klicke auf die Schaltfläche zur Schriftauswahl und wähle deine installierte Nerd Font.

## Konsole (Linux)

1. Wähle in der Navigationsleiste 'Settings', um die Einstellungen zu öffnen.
2. Klicke unter `Profiles` auf 'New' oder 'Edit' für das gewünschte `Profile`.
3. Nach der Eingabe der Konfiguration wählst du 'Appearance' -> Klicke bei Font auf 'Choose...' und wähle dann deine installierte Nerd Font.

## Termux (Android)

1. Benenne die gewünschte Schriftdatei um und verschiebe sie nach `~/.termux/font.ttf`.
2. Führe den Befehl `termux-reload-settings` aus, um die Änderungen anzuwenden.

:::tip
Nachdem du mit dem `font`-Modul Schriftdateien heruntergeladen hast, erkennt er, ob er in einer Termux-Umgebung läuft, und wechselt in einen interaktiven Auswahlmodus für eine einzelne Schriftart. Nach der Auswahl und dem Drücken von <kbd>Enter</kbd> werden die genannten Schritte automatisch ausgeführt und die Schriftart aktiviert.

```sh
x font
```
:::

## Schriftarten-Aktivierung überprüfen

Nachdem die Konfiguration abgeschlossen ist, solltest du deinen Terminalemulator oder Code-Editor unbedingt **neu starten**. Danach kannst du mit diesen Methoden prüfen, ob die Schriftart korrekt dargestellt wird:

*   **Powerline-/Oh-My-Posh-/Starship-Symbole anzeigen:** Wenn du eines dieser Werkzeuge nutzt, achte darauf, ob dein Prompt die richtigen Pfeile, Verzweigungen, Schlösser und anderen besonderen Symbole zeigt. Das ist der direkteste Weg, um zu prüfen, ob der Icon-Satz der Nerd Font aktiv ist.
*   **Dateityp-Icons anzeigen:** Nutze den Befehl `x yazi` oder `x eza -l --icons`. Wenn dein Dateimanager oder dein Theme (etwa `lsd` oder `eza` mit Nerd Font) das unterstützt, werden Datei- und Ordner-Icons angezeigt.
*   **Emoji anzeigen:** Tippe im Terminal ein paar Emoji-Zeichen ein (zum Beispiel `😀🚀✨`) und schau, ob sie farbig korrekt dargestellt werden.
*   **Code-Ligaturen:** Wenn du eine Schriftart mit Ligaturen installiert hast (etwa Fira Code), tippe im Terminal oder in VS Code `->`, `=>`, `!=`, `===` usw. und schau, ob sie zu einem schöneren einzelnen Symbol verschmelzen.

Wenn alle diese Prüfschritte erfolgreich sind, herzlichen Glückwunsch! Deine neue Schriftart ist in deinem Terminal und Editor erfolgreich aktiviert!
