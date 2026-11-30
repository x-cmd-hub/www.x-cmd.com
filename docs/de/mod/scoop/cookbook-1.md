---
url: /de/mod/scoop/cookbook-1.md
---

# x scoop - Erweiterte Nutzung von Scoop

## Einführung

`x scoop` ist ein erweitertes Paketmanagementwerkzeug für Windows auf Basis von Scoop. Scoop selbst ist ein leistungsfähiger Paketmanager, vergleichbar mit apt oder yum unter Linux. `x scoop` verbessert ihn aber, damit er benutzerfreundlicher und effizienter wird.

## Wichtigste Funktionen

::::ul
:::li Automatischer Download
`x scoop` vereinfacht Installation, Update und Deinstallation von Scoop, ohne zwischen verschiedenen Terminals wechseln zu müssen
:::

:::li Effizienzgewinn
Bindet `scoop-search` ein, was die Suche nach Software deutlich beschleunigt und die Nutzung spürbar angenehmer macht
:::

:::li Spiegel-Konfiguration
Mit einem Klick einen Spiegelserver im eigenen Land einrichten (z. B. Gitee), um die Downloadgeschwindigkeit zu erhöhen – besonders hilfreich für Nutzer in Festlandchina
:::

:::li Leistungsfähige Vervollständigung
Stellt eine intelligente Befehlsvervollständigung bereit, die das schnelle Eingeben von Befehlen erleichtert
:::

:::li Proxy-Unterstützung
Netzwerk-Proxys lassen sich einfach konfigurieren und einsetzen, um Netzwerkeinschränkungen zu umgehen
:::

:::li Vielfältige Erweiterungen
Bietet zahlreiche Unterbefehle, etwa `x scoop qs` (Schnellsuche), `x scoop ls` (installierte Apps auflisten), `x scoop config` (Konfigurationsverwaltung) und mehr
:::

:::li DuckDuckGo-Suche
Finde mit DuckDuckGo bequem Material rund um Scoop
:::

:::li KI-gestützte Suche
Verbindet sich mit dem KI-Modul, um Suchergebnisse zusammenzufassen und zu filtern, und liefert damit präzisere Informationen
:::
::::

## Schnellstart

### Installation

Zuerst musst du Scoop installieren. Die genauen Installationsschritte findest du in der offiziellen Dokumentation von Scoop. Nach der Installation kannst du `x scoop` nutzen.

### Grundlegende Nutzung

Hier sind einige häufig verwendete `x scoop`-Befehle:

::::ul
:::li Software installieren
`x scoop install <package>` z. B.: `x scoop install 7zip`
:::

:::li Software aktualisieren
`x scoop update <package>` oder `x scoop update`, um alle Softwarepakete zu aktualisieren
:::

:::li Software deinstallieren
`x scoop uninstall <package>`
:::

:::li Installierte Software auflisten
`x scoop ls` oder `x scoop list`
:::

:::li Software suchen
`x scoop search <keyword>` oder die schnellere Variante `x scoop qs <keyword>`
:::

:::li Software-Informationen anzeigen
`x scoop info <package>`
:::

:::li Alle installierbaren Programme auflisten
`x scoop la`
:::

:::li Spiegel verwalten
`x scoop mirror set gitee` (Gitee-Spiegel setzen)
:::

:::li Proxy konfigurieren
`x scoop config proxy http://your_proxy:port`
:::

:::li aria2 aktivieren/deaktivieren
`x scoop aria2 enable`/`x scoop aria2 disable`
:::

:::li DuckDuckGo-Suche nutzen
`x scoop : <keyword>` (z. B.: `x scoop : 7zip`)
:::

:::li KI-gestützte Suche nutzen
`x scoop :: <keyword>` (z. B.: `x scoop :: bucket`)
:::
::::

### Fortgeschrittene Nutzung

#### Konfigurationsdateien verwenden

`x scoop` unterstützt Konfigurationsdateien. Du kannst Konfigurationen über den Befehl `x scoop config` verwalten, etwa Proxy, Spiegel und Ähnliches.

#### Unterschiedliche Buckets verwenden

Scoop unterstützt mehrere Buckets (Softwarequellen). Neue Buckets fügst du mit `x scoop bucket add <bucket>` hinzu und installierst danach Software aus dem neuen Bucket. Zum Beispiel: `x scoop bucket add extras`

#### Native Scoop-Befehle ausführen

Wenn du native Scoop-Befehle ausführen musst, nutze `x scoop -- <scoop command>`. Zum Beispiel: `x scoop -- bucket list`

## Beispiele

::::ul
:::li 7zip über den Gitee-Spiegel installieren
```bash
x scoop mirror set gitee
x scoop install 7zip
```
:::

:::li Software über einen Proxy installieren
```bash
x scoop config proxy http://127.0.0.1:1080
x scoop install git
```
:::

:::li Schnellsuche nach VSCode
```bash
x scoop qs vscode
```
:::

:::li Mit DuckDuckGo nach Scoop-Buckets suchen
```bash
x scoop : bucket
```
:::

:::li KI nutzen, um Informationen zu Scoop-Buckets zusammenzufassen
```bash
x scoop :: bucket
```
:::
::::

## Zusammenfassung

`x scoop` vereinfacht den Einsatz von Scoop erheblich und bringt zahlreiche zusätzliche Funktionen mit, die Effizienz und Nutzungserlebnis verbessern. Ob Einsteiger oder erfahrene Nutzer – du profitierst auf jeden Fall davon. Mehr Informationen findest du auf der [offiziellen x-cmd-Website](https://x-cmd.com).
