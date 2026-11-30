---
url: /de/mod/font/cookbook-1.md
---

# `x font` -- Schriftarten installieren und das Terminal verschönern

Wir bekommen oft im Hintergrund Fragen, warum das Terminal Textwirrwarr anzeigt und wie man zu Powerline-Symbolen oder den verschiedenen Programmier-Icons kommt. Wenn du das gleiche Problem hast, dann ist das Modul `x font` genau für dich gemacht.

Das Modul `x font` soll einen schnellen und bequemen Weg bieten, [Nerd Fonts](https://www.nerdfonts.com/) und [Noto Fonts](https://fonts.google.com/noto) zu installieren. Im Kern löst es folgende Probleme:

::::ul
:::li Automatisierte Installation
Hilft den Nutzern, je nach Anwendungsfall automatisch `brew`, `apt` oder den direkten Download zu erkennen und die Schriftarten global zu installieren
:::

:::li Optimierung für die China-Region
Für Nutzer in China haben wir Installationsmethoden und Download-Quellen optimiert, um mögliche Netzwerkprobleme zu vermeiden und sicherzustellen, dass die Schriftarten reibungslos heruntergeladen und installiert werden können
:::

:::li Terminal verschönern
Durch die Installation von Nerd Fonts mit einer großen Anzahl an Icon-Glyphen können dein Terminal, TUI-Programme (wie Neovim, tmux, lazygit usw.) und diverse Prompts (wie Oh My Posh, Starship) verschiedene Icons und Symbole korrekt anzeigen – damit sind die "Tofu-Blöcke" und der Textwirrwarr vorbei
:::
::::

## Textwirrwarr ade, schönes Terminal willkommen

In modernen Entwicklungsumgebungen ist ein schönes und leistungsfähiges Terminal der Schlüssel zu mehr Effizienz und guter Laune. Viele beliebte Terminal-Werkzeuge, Plugins und Themes (wie Oh My Posh, Starship, Neovim-Plugins, Powerline usw.) brauchen bestimmte Schriften, um diverse Icons, Symbole und Ligaturen darzustellen. Wenn deine Terminal-Schrift nicht richtig konfiguriert ist, siehst du:

::::ul
:::li Textwirrwarr oder "Tofu-Blöcke"
Bestimmte Zeichen lassen sich nicht darstellen und erscheinen als Kästchen oder Fragezeichen
:::

:::li Fehlende Icons
Die hübschen Icons in Prompts oder Werkzeugen werden nicht angezeigt
:::

:::li Schlechte Typografie
Code-Ligaturen greifen nicht und beeinträchtigen das Lesen von Code
:::
::::

`x font` ist genau dafür geboren worden.

## Was sind Nerd Fonts?

![nerd-fonts](/de/image/mod/font.1_1.webp)

[Nerd Fonts](https://www.nerdfonts.com/) ist ein Projekt, das beliebte Programmierschriften (wie Fira Code, JetBrains Mono, Hack, Cascadia Code usw.) mit einer großen Menge an Icon-Glyphen vereint. Diese Icon-Glyphen stammen aus mehreren bekannten Icon-Bibliotheken, darunter:

- **Font Awesome**
- **Devicons**
- **Octicons**
- **Powerline Symbols**
- **Material Design Icons**
- ...und mehr!

Mit installierten Nerd Fonts kann dein Terminal diese vielfältigen Icons anzeigen und deine Kommandozeile wird intuitiver und schöner.

## Was sind Noto Fonts?

[Noto Fonts](https://fonts.google.com/noto) ist eine von Google entwickelte Schriftfamilie, die alle Sprachen der Welt unterstützen und die "Tofu-Blöcke" beseitigen soll (also die Kästchen, die erscheinen, wenn eine Schrift bestimmte Zeichen nicht unterstützt). Darunter ist die Schrift **Noto Color Emoji** entscheidend, um Farb-Emoji im Terminal korrekt darzustellen, besonders wenn es um Texte mit chinesischen, japanischen, koreanischen und anderen Zeichen geht.

## `x font` im Detail

Das Modul `x font` soll die Schriftinstallation vereinfachen, damit du dich nicht darum kümmern musst, ob im Hintergrund `brew` oder `apt` läuft, und nicht manuell herunterladen und entpacken musst.

### TLDR (Schnellstart)

Aktiviere das interaktive `fzf`-TUI, um Schriftarten auszuwählen und herunterzuladen

```sh
x font i
```

Da Terminal-Nutzung sowie die Icons und Ligaturen, die gängige TUI-Programme hübscher machen, im Vordergrund stehen, empfehlen wir **Fira Code Nerd Font**.

```sh
x font install nerd/FiraCode
# Oder
x font nerd installl FiraCode
```

### Wichtigste Unterbefehle

::::ul
:::li Schriftart installieren (`install` / `i`)
Das ist der am häufigsten genutzte Befehl in `x font`, mit dem du eine bestimmte Nerd Font installierst.
```bash
x font install nerd/<font_name>
# Beispiele:
x font i nerd/FiraCode         # Installiere Fira Code Nerd Font (empfohlen)
x font i nerd/CascadiaCode     # Installiere CaskaydiaCove Nerd Font
x font i nerd/JetbrainsMono    # Installiere JetBrains Mono Nerd Font
x font i nerd/CascadiaCode     # Installiere Cascadia Code Nerd Font
```
`x font` erkennt dein Betriebssystem automatisch, wählt die Download-Quellen aus, installiert in das passende Systemverzeichnis und aktualisiert mit `fc-cache` den Cache des Schriftartenverzeichnisses
:::

:::li Nerd Fonts auflisten (`nerd ls`)
Wenn du nicht sicher bist, welche Nerd Fonts zur Installation verfügbar sind, kannst du mit diesem Befehl die unterstützte Liste ansehen.
```bash
x font nerd
## Oder
x font nerd ls
```
Der Befehl listet alle Nerd Fonts auf und aktiviert das interaktive `fzf`-TUI, um Schriftinformationen anzusehen und Schriftarten zum Download auszuwählen
:::

:::li Hilfe abrufen (`-h` / `--help`)
Wenn du einen Befehl vergisst oder mehr Optionen sehen willst, kannst du jederzeit den Hilfebefehl nutzen.
```bash
x font -h
```
:::
::::

::: warning
Nachdem du die Schriftarten ins System installiert hast, musst du sie noch auf die konkreten Terminals und Editoren anwenden. Verschiedene Editoren haben unterschiedliche Konfigurationswege.
:::

## Hinweis

Nachdem du die Schriftarten ins System installiert hast, <u>musst du sie noch auf die konkreten Terminals und Editoren anwenden</u>. Verschiedene Editoren haben unterschiedliche Konfigurationswege. Wir haben einige Wege zusammengestellt, schau im [nächsten Kapitel](/de/mod/font/cookbook-2.md) nach.

## FAQ und Fehlerbehebung

::::ul
:::li Textwirrwarr oder "Tofu-Blöcke"
**Ursache:** Der häufigste Grund ist, dass das Terminalemulator nicht für die Nutzung von Nerd Fonts konfiguriert ist oder die installierte Schrift keine Nerd-Fonts-Version ist.
**Lösung:** Stelle sicher, dass du Nerd Fonts über `x font` installiert hast und dein Terminalemulator entsprechend den obigen Schritten konfiguriert ist, mit einem Fontnamen, der auf "Nerd Fonts" endet.
:::

:::li Icons werden nicht angezeigt
**Ursache:** Wie oben, das Terminal ist nicht für die Nutzung von Nerd Fonts konfiguriert, oder das von dir genutzte Werkzeug (wie Oh My Posh) hat einen Icon-Satz konfiguriert, der nicht vollständig zu deinen installierten Nerd Fonts passt.
**Lösung:** Prüfe, ob die Font-Konfiguration des Terminals stimmt. Bleiben die Probleme bestehen, sieh in der Konfiguration deines Werkzeugs nach und stelle sicher, dass der dort verwendete Icon-Satz in deinen Nerd Fonts enthalten ist.
:::

:::li Netzwerkprobleme führen zu Download-Fehlern
**Ursache:** Obwohl `x font` für die Netzwerke in der China-Region optimiert ist, können gelegentlich Schwankungen auftreten.
**Lösung:** Führe den Befehl `x font install` erneut aus. Bleibt das Problem bestehen, prüfe deine Netzwerkverbindung oder lade die Schriftdateien manuell von der [offiziellen Nerd-Fonts-Website](https://www.nerdfonts.com/font-downloads) herunter und installiere sie.
:::
::::

## Empfohlene Schriften

::::ul
:::li Fira Code Nerd Font
**Empfehlungsgrund:** Hervorragende Lesbarkeit, schöne Ligaturen (etwa `->` als Pfeil), breite Unterstützung und Verbreitung in der Community. Die bevorzugte Programmierschrift vieler Entwickler.
`x font nerd install FiraCode`
:::

:::li CaskaydiaCove Nerd Font
**Empfehlungsgrund:** [Cascadia Code](https://github.com/microsoft/cascadia-code) ist eine von Microsoft eigens für Entwickler entworfene Monospace-Programmierschrift und zugleich die Standardschrift von Windows Terminal, mit hervorragender Lesbarkeit und Optik. Caskaydia Cove ist eine Neubündelung durch das Nerd-Fonts-Projekt, die zusätzlich eine große Anzahl an Programmier-Symbolen und Icons mitbringt.
`x font nerd install CascadiaCode`
:::

:::li JetBrains Mono Nerd Font
**Empfehlungsgrund:** Ganz auf Entwickler abgestimmt, mit eigenwilligen Glyphenformen und hervorragender Lesbarkeit, unterstützt ebenfalls Ligaturen und ist eine weitere sehr beliebte Wahl.
`x font nerd install JetbrainsMono`
:::

:::li NotoSansM Nerd Font
**Empfehlungsgrund:** Sorgt dafür, dass dein Terminal Farb-Emoji korrekt anzeigt, statt schwarz-weiße oder fehlende Emoji zu zeigen.
`x font nerd install Noto`
:::
::::

## Zusammenfassung

Das Modul `x font` vereinfacht die Installation von Nerd Fonts und Noto Fonts enorm, besonders weil es den Schmerzpunkt des Netzwerk-Downloads für Nutzer in China löst. Mit einfachen Befehlen bringst du frisches Leben in dein Terminal, verabschiedest dich vom Textwirrwarr und den fehlenden Icons und genießt eine wirklich schöne und effiziente Entwicklungsumgebung.

Ab jetzt sieht dein Terminal auch gut aus!
