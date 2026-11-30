---
url: /de/mod/claude/cookbook-7.md
---

# Claude Code Statusleiste anpassen - x claude stl mit 70+ Farbschemata

Mit dem Befehl `x claude stl` steuerst du die Statusleiste am unteren Rand der Claude-Code-Terminaloberfläche und baust dir so deine persönliche, immersive Entwicklungsumgebung.

- 📊 Informationsübersicht: Die Statusleiste ist nicht bloße Dekoration, sie ist ein Dashboard. Sie zeigt in Echtzeit das aktuelle Modell, den Token-Verbrauch, den Arbeitspfad und den Kontextstatus – die Umgebungsinformationen beim Programmieren bleiben stets im Blick.
- 🎨 Stildefinition: Löse dich von der Standardoberfläche. Indem du zwischen mehreren Farbschemata wie el, ice, dracula usw. wechselst, fügst du Claude Code in das Farbschema deines Terminals ein.
- 🚀 Schnelles Umschalten: Keine mühsamen Konfigurationsdateien nötig, ein einziger Befehl genügt, um frei zwischen unterschiedlichen Layouts und Stilen zu wechseln und den Geschmack in den verschiedenen Situationen zu treffen.

## Standard-Farbschema (el)

Wenn du das Standard-Farbschema el (Elegant) verwenden willst, führe einfach den Setup-Befehl aus. Das ist in der Regel die empfohlene Konfiguration für den Einstieg.

```bash
x claude stl setup
```

![1](/de/image/mod/claude.5_1.webp)

## Weitere Farbschemata

`x claude stl` unterstützt mehrere verbreitete Farbschemata. Mit dem Parameter `--theme` gibst du dein bevorzugtes Farbschema an.

### Ice-Farbschema

Für alle, die eine frische, kühle Optik bevorzugen.

```bash
x claude stl setup --theme ice
```

![2](/de/image/mod/claude.5_2.webp)

### Dracula-Farbschema

Klassisches dunkles High-Contrast-Farbschema, geeignet für lange Programmier-Sessions.

```bash
x claude stl setup --theme dracula
```

![3](/de/image/mod/claude.5_3.webp)

## Häufige Fragen (FAQ)

### F1: Welche Farbschemata werden unterstützt?

`x claude stl` bringt aktuell 70+ sorgfältig ausgewählte Farbschemata mit – vom klassischen Solarized und Monokai bis zu den modernen Stilen von Dracula und Nord. Das reicht für den Geschmack der meisten Entwickler.

Du musst dir nicht alle Namen merken. Gibst du `x claude stl setup --theme` ein und drückst die TAB-Taste, siehst du alle aktuell unterstützten Farbschemata und kannst eines auswählen.

### F2: Muss ich Claude Code nach einem Farbschemawechsel neu starten?

Nein. x-cmd will dir ein reibungsloses Konfigurationserlebnis bieten. In der Regel ist das Farbschema direkt nach dem Befehl und dem erfolgreichen Wechsel aktiv. Du musst deinen Arbeitsfluss nicht unterbrechen und Claude Code nicht neu starten – der neue Stil der Statusleiste erscheint sofort am unteren Rand deines Terminals.

### F3: Kann ich Farben oder Layouts vollständig selbst anpassen?

Anpassungen durch Nutzer sind derzeit nicht verfügbar.

Der aktuelle Mechanismus basiert auf dem schnellen Wechsel zwischen vorgefertigten, hochwertigen Farbschema-Bibliotheken. Wenn die vorhandenen Farbschemata deinen Wünschen nicht genügen oder du ein bestimmtes Farbschema aufgenommen sehen möchtest, [reiche gern ein Issue im Projekt-Repository](https://github.com/x-cmd/x-cmd) ein – wir ziehen eine Unterstützung in künftigen Updates in Betracht.
