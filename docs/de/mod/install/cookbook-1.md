---
url: /de/mod/install/cookbook-1.md
---

# x install - Dein Schweizer Taschenmesser für plattformübergreifende Softwareinstallationen

In der Kommandozeilenwelt ist Software installieren eine Alltagsaufgabe. Aber wurdest du schon mal frustriert, wenn du auf verschiedenen Betriebssystemen (Linux-Distributionen, macOS, Windows/WSL) die richtigen Installationsbefehle finden und ausführen musstest? `apt`, `yum`, `dnf`, `pacman`, `brew`, `scoop`, `winget`... Unterschiedliche Paketmanager, unterschiedliche Befehlsformate, manchmal sind PPAs oder eine Quellenkonfiguration nötig — all das kann deinen Workflow unterbrechen.

Mit `x install` kannst du dich von all dem verabschieden! Wie ein Schweizer Taschenmesser soll es dein einheitlicher Einstiegspunkt für Softwareinstallationen sein und dir helfen, schnell die Installationsbefehle zu finden und auszuführen, die zu deinem aktuellen System passen.

<Terminal demo="/cookbook/mod/install.en.json" size="large" />

## Interaktives Entdecken: dein persönlicher Software-Marktplatz

Wenn du nur eine vage Vorstellung von der Software hast, die du installieren willst, oder sehen möchtest, welche Schätze in der Sammlung von `x install` liegen, öffnet der direkte Aufruf von `x install` eine mächtige interaktive Oberfläche (typischerweise auf Basis von `fzf` oder ähnlichen Werkzeugen).

```sh
x install
```

![x install](/de/image/mod/install.1_1.en.webp)

In dieser Oberfläche kannst du:

::::ol
:::li Unscharfe Suche
Gib Stichwörter ein, und die Liste filtert in Echtzeit, um die gesuchte Software schnell zu finden
:::

:::li Vorschau in Echtzeit
Wähle eine Software aus, und das Vorschaufenster rechts zeigt sofort die detaillierten Informationen dazu an, darunter:
- Name der Software (Name)
- Offizielle Homepage (Homepage)
- Beschreibung (Description)
- Hauptsprache (Language)
- **Key Installation Command (cmd)**: `x install` zeigt je nach aktuellem Betriebssystem und Umgebung intelligent die passendste Installationsmethode und ihre Quelle an
:::

:::li Auswählen und ausführen
Wenn du die gewünschte Software gefunden hast, drück die Eingabetaste, und `x install` führt dich durch Bestätigen und Ausführen des gewählten Installationsbefehls
:::
::::

Diese interaktive Erfahrung ist, als hättest du einen tragbaren Software-Marktplatz auf Abruf dabei.

## Präzisionsschlag: Installationsanweisungen direkt bekommen

Wenn du genau weißt, welche Software du installieren willst, etwa `docker` oder `dust`, kannst du den Softwarenamen direkt als Argument an `x install` übergeben.

```sh
x install docker
x install dust
```

`x install` schlägt schnell Informationen zu `docker` nach, analysiert deine aktuelle Systemumgebung (etwa ob es Ubuntu oder macOS ist) und listet dann die empfohlenen Installationsbefehle klar auf. Gibt es mehrere Installationsmethoden (etwa System-Paketmanager, offizielle Skripte, Snap usw.), kann es dir mehrere zur Auswahl anbieten. Nach der Bestätigung beginnt die Installation.

Ob es sich um verbreitete Entwicklungstools oder um Nischen-Utilities handelt: Solange es in der `x install`-Datenbank steht, bekommst du auf diesem Weg schnell die Installationsanleitung und kannst die Installation ausführen.

## Bleib aktuell: Aktualisiere deine Installationsdatenbank

Die Softwarewelt ändert sich schnell, neue Versionen und Installationsmethoden kommen ständig dazu. Damit die Informationen von `x install` aktuell und wirksam bleiben, musst du ihre Metadaten regelmäßig aktualisieren.

```sh
x install --update
```

::: tip
Führt man diesen Befehl aus, holt x-cmd die aktuelle Software-Installationsdatenbank von der konfigurierten Quelle, damit du immer die neuesten und besten Installationsmethoden findest
:::

---

`x install` vereinfacht die Komplexität plattformübergreifender Softwareinstallationen durch die knappe Interaktion und die intelligente Backend-Logik erheblich. Ob du ein Neuling auf der Kommandozeile bist oder ein erfahrener Anwender: Du sparst dir eine Menge Zeit beim Suchen nach Dokumentation und Befehlen und kannst dich auf das Wesentliche konzentrieren. Probier `x install` aus und erlebe einen flüssigeren Kommandozeilen-Workflow!
