---
url: /de/mod/font/cookbook-3.md
---

# Schriften in den Paketmanagern des Systems

Manchmal ist es nicht bequem, x-cmd zu installieren; trotzdem kannst du Schriften auf dem Zielhost mit dessen eigenem Paketmanager installieren.

## brew -- Für macOS und Linux (über Linuxbrew)

Brew-Schriftarten-Pakete beginnen meist mit `font-` und liegen gewöhnlich im Cask-Repository `homebrew/cask-fonts`.

**Schriften suchen**

Um alle verfügbaren Schriftarten-Pakete zu suchen, kannst du Folgendes verwenden:

```bash
brew search font-
```

Alternativ, wenn du einen Teil des Schriftartnamens kennst, etwa `fira-code`:

```bash
brew search font-fira-code
```

**Schriften installieren**

Um Fira Code Nerd Font zu installieren:

```bash
brew install font-fira-code-nerd-font
```

Um Noto Sans CJK zu installieren:

```bash
brew install font-noto-sans-cjk
```

Um Hack Nerd Font zu installieren:

```bash
brew install font-hack-nerd-font
```

## apt -- Für Debian, Ubuntu, Kali und ähnliche Distributionen

`apt` ist der Paketmanager von Debian und seinen Ableitungen (etwa Ubuntu, Kali Linux und Mint). Schriftarten-Pakete beginnen meist mit `fonts-`.

**Paketlisten aktualisieren**

Vor der Suche und der Installation empfiehlt es sich, die lokale Paketliste zu aktualisieren:

```bash
sudo apt update
```

**Schriften suchen**

Um Schriften zu suchen, nutze den Befehl `apt search`. Zum Beispiel, um alle Schriftarten-Pakete zu suchen:

```bash
apt search fonts-
```

Um bestimmte Schriften wie `fira` oder `noto` zu suchen:

```bash
apt search fonts-fira
apt search fonts-noto
```

**Schriften installieren**

Um die Fira Code-Schriftart zu installieren:

```bash
sudo apt install fonts-firacode
```

Um die Noto CJK-Schriftart zu installieren (sie enthält chinesische, japanische und koreanische Zeichen):

```bash
sudo apt install fonts-noto-cjk
```

Um Powerline-Schriften zu installieren (werden häufig zur Terminal-Anpassung verwendet):

```bash
sudo apt install fonts-powerline
```

**Hinweise zu Nerd Fonts**

Die offiziellen Debian/Ubuntu-Repositories stellen nicht alle aktuellen Nerd Fonts direkt bereit. Möglicherweise musst du:
1.  Basis-Schriften wie `fonts-hack-ttf` oder `fonts-fira-code` installieren und dann die gepatchten Nerd-Font-Versionen manuell herunterladen.
2.  Ein Drittanbieter-PPA (Personal Package Archive) hinzufügen, etwa `ppa:rael-gc/ubuntu-fonts` (bitte prüfe dessen Sicherheit selbst).
3.  Direkt aus dem Nerd-Fonts-Repository auf GitHub herunterladen und manuell installieren (die empfohlene Variante, weil sie am flexibelsten ist).

## apk -- Für Alpine Linux

`apk` ist der Paketmanager von Alpine Linux, bekannt für seine Leichtigkeit und Sicherheit.

**Paketlisten aktualisieren**

Vor der Suche und der Installation empfiehlt es sich, die lokale Paketliste zu aktualisieren:

```bash
sudo apk update
```

**Schriften suchen**

Um Schriften zu suchen, nutze den Befehl `apk search`. Zum Beispiel:

```bash
apk search font-
```

Um bestimmte Schriften wie `noto` zu suchen:

```bash
apk search font-noto
```

**Schriften installieren**

Um die Noto-Schriftart zu installieren:

```bash
sudo apk add font-noto
```

Um die Fira Code-Schriftart zu installieren (falls verfügbar):

```bash
sudo apk add font-fira-code
```

**Hinweise zu Nerd Fonts**

Die offiziellen Repositories von Alpine Linux bieten direkt weniger Nerd Fonts an. In der Regel musst du:
1.  Nerd Fonts manuell herunterladen und in Verzeichnisse wie `/usr/share/fonts/TTF/` oder `/usr/local/share/fonts/` legen.
2.  `fc-cache -fv` ausführen, um den Schriftarten-Cache zu aktualisieren.

## pacman -- Für Arch Linux, Manjaro, EndeavourOS und ähnliche Distributionen

`pacman` ist der Paketmanager von Arch Linux und dessen Ableitungen (etwa Manjaro).

**Paketlisten aktualisieren**

Vor der Suche und der Installation empfiehlt es sich, die lokale Paketdatenbank zu synchronisieren:

```bash
sudo pacman -Sy
```

**Schriften suchen**

Um Schriften zu suchen, nutze den Befehl `pacman -Ss`. Zum Beispiel:

```bash
pacman -Ss font
```

Um Nerd Fonts zu suchen:

```bash
pacman -Ss nerd-font
```

**Schriften installieren**

Um die Fira Code-Schriftart zu installieren:

```bash
sudo pacman -S ttf-fira-code
```

Um die Noto CJK-Schriftart zu installieren:

```bash
sudo pacman -S noto-fonts-cjk
```

Um gängige Nerd Fonts zu installieren (etwa Hack Nerd Font):

```bash
sudo pacman -S ttf-hack-nerd
```

Um Nerd Fonts Symbols zu installieren (falls eine separate Symbolschrift gebraucht wird):

```bash
sudo pacman -S ttf-nerd-fonts-symbols
```

**Hinweise zum AUR (Arch User Repository)**

Viele der neuesten oder weniger verbreiteten Nerd Fonts findet man in den offiziellen Repositories nicht, sie lassen sich aber im AUR (Arch User Repository) finden. Für die Installation von AUR-Paketen brauchst du üblicherweise einen AUR-Helfer (etwa `yay` oder `paru`).

Zum Beispiel, um Fira Code Nerd Font mit `yay` zu installieren:

```bash
yay -S ttf-fira-code-nerd
```

## scoop -- Für Windows

`scoop` ist ein Kommandozeilen-Installer für Windows, ähnlich wie Homebrew unter macOS. Er organisiert Softwarepakete über sogenannte "Buckets".

**Scoop installieren (falls noch nicht installiert)**

Führe Folgendes in PowerShell aus:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # Muss nur einmal ausgeführt werden
irm get.scoop.sh | iex
```

**Font-Buckets hinzufügen**

Die Schriften von Scoop liegen meist in Buckets wie `nerd-fonts` oder `extras`. Diese Buckets musst du zuerst hinzufügen:

```powershell
scoop bucket add nerd-fonts
scoop bucket add extras
```

**Schriften suchen**

Um Schriften zu suchen, nutze den Befehl `scoop search`. Zum Beispiel:

```powershell
scoop search font
```

Um Nerd Fonts zu suchen:

```powershell
scoop search nerd-font
```

**Schriften installieren**

Um Fira Code Nerd Font zu installieren:

```powershell
scoop install fira-code-nerd-font
```

Um Hack Nerd Font zu installieren:

```powershell
scoop install hack-nerd-font
```

Um Noto Fonts zu installieren (eventuell im Bucket `extras` zu finden):

```powershell
scoop install noto-fonts
```

**Tipps**

*   Über `scoop` installierte Schriften werden gewöhnlich automatisch im Windows-Schriftartenverzeichnis registriert.
*   Nach der Installation musst du dein Terminal oder deine Anwendungen neu starten, damit die neu installierten Schriften erscheinen.
*   `scoop` bietet einen sehr bequemen Weg, Schriften unter Windows zu verwalten – besonders Nerd Fonts.
