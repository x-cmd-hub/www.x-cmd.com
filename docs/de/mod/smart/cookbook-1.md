---
url: /de/mod/smart/cookbook-1.md
---

# x smart - Der Disk-Health-Assistent für dein Terminal

Der Zustand der Festplatte ist entscheidend für Datensicherheit und einen stabilen Systembetrieb. `smartctl` ist ein leistungsfähiges Kommandozeilenwerkzeug, um die SMART-Daten (Self-Monitoring, Analysis, and Reporting Technology) von Festplatten (HDDs) und Solid-State-Drives (SSDs) zu überwachen und auszugeben. `smartctl` direkt zu verwenden erfordert aber eine manuelle Installation, das Merken komplexer Parameter und das Angeben von Gerätepfaden – für Nutzer, die mit Linux/Unix nicht vertraut sind, eine echte Hürde.

`x smart` wurde geschaffen, um diese Schmerzpunkte zu lösen. Es ist ein Disk-Health-Werkzeug für dein Terminal, das allen Nutzern ein bequemes, intuitives Prüfen des Festplattenzustands ermöglicht. Mit `x smart` musst du `smartctl` nicht installieren und keine Gerätepfade auswendig lernen, um schnell an die SMART-Informationen der Festplatte zu kommen.

::: warning
Der Befehl smartctl braucht Root-Rechte, um auf die SMART-Daten der Festplatte zuzugreifen. Wenn du Linux-Nutzer bist, ruft x smart automatisch das sudo-Modul auf, um die Befehle auszuführen – du musst das sudo-Präfix also nicht manuell davor setzen
:::

## Schnellstart: Interaktive Übersicht der Festplatten

Die häufigste und intuitivste Nutzung von `x smart` ist, den Befehl direkt auszuführen. Er listet die lokalen Festplatten im interaktiven Modus auf, sodass du leicht auswählen kannst, welche Platte geprüft werden soll.

```sh
# Entspricht x smart --app
x smart
```

![smart_app](/de/image/mod/smart.1.webp)

Dieser Befehl listet alle verfügbaren Festplatten auf und lässt dich auswählen, welche geprüft werden soll. Nach der Auswahl werden die detaillierten SMART-Informationen zu dieser Platte angezeigt.

## SMART-Informationen für eine bestimmte Festplatte anzeigen

Wenn du detaillierte Informationen zu einer bestimmten Festplatte möchtest, hänge einfach den Parameter `-a` und den Gerätepfad hinter `x smart` an:

```sh
x smart -a /dev/sda  # Linux
x smart -a c:        # Windows
```

![smart_a](/de/image/mod/smart.2.webp)

Dieser Befehl gibt die detaillierten SMART-Informationen zur angegebenen Festplatte aus, genau wie die Ausgabe nach der Auswahl einer Platte im interaktiven Modus. Das ist sehr nützlich für die Skriptautomatisierung oder um schnell bestimmte Festplatten zu prüfen. Übliche Gerätepfade sind `/dev/sda` und `/dev/nvme0n1` unter Linux sowie `/dev/disk0` unter macOS.

## Mit KI für eine intelligente Analyse des Festplattenzustands

Die Stärke von `x smart` liegt nicht nur im Abrufen der Rohdaten, sondern auch in der nahtlosen Integration mit den KI-Modulen von `x-cmd` (wie `@gemini`), um die Daten zum Festplattenzustand intelligent zu analysieren und zu berichten.

### Bericht zum Festplattenzustand erzeugen

Du kannst die Ausgabe von `x smart` direkt mit (`|`) an das Modul "@gemini" weiterreichen und dir so einen professionellen Bericht zum Festplattenzustand erzeugen lassen.

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

![smart_gemini_report](/de/image/mod/smart.3.webp)

Dieser Befehl nimmt die SMART-Daten von `/dev/disk0` als Eingabe, und `@gemini` analysiert anhand dieser Daten den Zustand der Festplatte und erzeugt einen leicht verständlichen Bericht, der mögliche Probleme und Empfehlungen herausarbeitet.

### Interaktiv über den Plattenstatus sprechen

Wenn du einen bestimmten Wert der Festplatte genauer untersuchen oder Fragen zum Bericht hast, kannst du direkt ein Gespräch mit der KI führen.

```sh
x smart -a /dev/disk0 | @gemini
```

Nach dem Ausführen startet `@gemini` eine interaktive Sitzung, in der die SMART-Daten der Festplatte bereits geladen sind. Du kannst der KI direkt Fragen stellen, etwa "Wie ist der Zustand dieser Festplatte?", "Was repräsentiert das Attribut `Reallocated_Sector_Ct`?" oder "Sollte ich mir Sorgen wegen `Current_Pending_Sector` machen?", und die KI gibt dir auf Basis der Daten professionelle Antworten.

## Offizielle Dokumentation von smartmontools.com durchsuchen

Wenn du beim Ansehen der SMART-Daten auf unbekannte Attribute oder Fehlercodes stößt oder mehr über `smartctl` lernen möchtest, bietet `x smart` eine bequeme Suche in der offiziellen Dokumentation.

```sh
x smart : disk health
```

Dieser Befehl nutzt DuckDuckGo, um auf der Website `smartmontools.com` nach dem Inhalt "disk health" zu suchen, und zeigt die Suchergebnisse in einer interaktiven Tabelle an. Du kannst die Ergebnisse bequem durchstöbern und so die offiziellen Unterlagen finden, die du brauchst.

::: tip
x smart lässt sich mit KI-Modulen kombinieren, um den Zustand der Festplatte automatisch zu analysieren
:::

## Weitere Informationen

Besuche unsere Homepage für weitere Informationen: https://x-cmd.com/mod/smart
