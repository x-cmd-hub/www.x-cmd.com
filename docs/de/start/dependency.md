---
url: /de/start/dependency.md
---

# Laufzeitabhängigkeiten

`x-cmd` folgt von Anfang an der **Grundsatz minimaler Abhängigkeiten**, damit du x-cmd in verschiedenen Systemumgebungen ohne zusätzliche komplexe Komponenten installieren und reibungslos ausführen kannst.

## Kernabhängigkeiten zu bereits vorhandenen Systemwerkzeugen

Der Betrieb von x-cmd stützt sich auf grundlegende Werkzeuge, die das System mitbringt (etwa ls, cat, mkdir, find, curl, awk). Für andere Werkzeuge zur Funktionserweiterung (etwa `7za`, `yq`, `fzf`) sucht x-cmd beim ersten Gebrauch in der aktuellen Umgebung. Wenn sie nicht gefunden werden, lädt x-cmd sie aus der offiziellen pkg-Quelle von x-cmd (bei den wenigen, die das pixi-Schema verwenden, aus der offiziellen conda-Quelle), ohne dass du sie manuell vorinstallieren musst.

::::ul
:::li `curl`/`wget`
Die Netzwerkanfragen von x-cmd hängen hauptsächlich von `curl` ab. Ist curl in der Umgebung nicht verfügbar, verwendet x-cmd automatisch `wget`, um curl herunterzuladen.
:::
:::li `awk`
Die Textverarbeitung von x-cmd stützt sich stark auf awk.
:::
::::

## Über AWK

Die `awk`-Versionen in verschiedenen Umgebungen können sich unterscheiden, etwa bei regulären Ausdrücken, UTF-8-Unterstützung, Cache-Strategien bei der Stream-Verarbeitung usw. Wir haben uns um gute Kompatibilität bemüht. Wenn dir dabei Probleme auffallen, eröffne bitte ein [issue](https://github.com/x-cmd/x-cmd/issues).

:::tip Zur Erleichterung der Fehlerreproduktion und Eingrenzung gib bitte im Issue die **Fehlermeldungen/Screenshots**, die **Systemumgebung**, die **AWK-Version** und weitere relevante Informationen an.
:::

### Gängige AWK-Implementierungen

| awk | System | Version |
| --- | --- | --- |
| mawk | debian/ubuntu-Serie | 1.3.3/1.3.4 |
| nawk | macos | die in macOS 11 (Big Sur, veröffentlicht 2020) und neueren Systemen vorinstallierte nawk-Version |
| busybox-awk | alpine | |
| gawk | arch/redhat/fedora und andere Systeme | |

### MacOS und nawk

**Die awk-Bibliothek von x-cmd ist nach Dateien organisiert**, während das awk, das mit MacOS 10 (Catalina) mitkommt, eine ältere Version von nawk ist, die mehrere `-f <awk-filepath>`-Argumente nicht akzeptiert. Die Verwendung von x-cmd in dieser Umgebung führt zu dem Fehler: `/usr/bin/awk: too many -f options`.

:::warning Warum wird die Kompatibilität mit älteren nawk-Versionen nicht unterstützt?
Beim Entwurf des awk-Moduls im Jahr 2022 wurden mehrere alternative Lösungen ausprobiert (etwa das Zusammenführen der awk-Dateien zur Laufzeit), die Nachteile lagen aber auf der Hand:
1. Zur Laufzeit kommen temporäre Dateien hinzu, was zusätzliche Belastung des Dateisystems und Verwaltungskosten bedeutet
2. Bei jedem Start muss geprüft werden, ob die Abhängigkeitsdateien aktualisiert wurden, was den Start verlangsamt
3. Mehrere x-cmd-Versionen unter demselben Benutzer erhöhen den Verwaltungsaufwand für die erzeugten Dateien

Da die Anzahl der awk-Versionen ohne diese Unterstützung immer kleiner wird, wurde beschlossen, diese nawk-Version nicht mehr zu unterstützen.
:::

**Lösungen**:

::::ol
:::li Option 1: AWK aktualisieren
Du kannst mit dem Befehl `x cosmo use awk` die von cosmo bereitgestellte awk-Binärdatei holen. Sobald x-cmd in der Umgebung geladen ist, wird dieses awk bevorzugt; alternativ installierst du GAWK mit Homebrew (`brew install gawk`).
:::
:::li Option 2: MacOS-System aktualisieren
Es wird dringend empfohlen, deine macOS-Version zu aktualisieren; einerseits unterstützen neue macOS-Versionen bis 2024 weiterhin Intel-Versionen, andererseits bringt ein Update zeitnahe Sicherheitsupdates mit sich.
:::
::::
