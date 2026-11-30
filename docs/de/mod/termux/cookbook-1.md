---
url: /de/mod/termux/cookbook-1.md
---

# Termux - Eine portable Terminal-Umgebung aufbauen

Termux ist eine Terminal-Anwendung für Android-Systeme, die eine Linux-ähnliche Umgebung mitbringt. Damit kannst du auf dem Handy die üblichen Shells, Paketmanager, Programmiersprachen (etwa Python, Node.js), Versionsverwaltungstools (etwa Git) und Werkzeuge für Fernzugriff (etwa SSH) nutzen.

Für Entwickler, die jederzeit Aufgaben erledigen müssen, für Systemadministratoren und für Nutzer von Automatisierungsskripten bietet Termux eine schlanke, flexible Mobilplattform, die keine Root-Rechte braucht.

---

## Nutze `x termux`, um dein Termux-Erlebnis zu verbessern

`x termux` ist ein erweiterter Befehlssatz, den [x-cmd](https://x-cmd.com) eigens für die Termux-Umgebung entwickelt hat. Ziel ist es, Abläufe zu vereinfachen, die Konfiguration effizienter zu machen und neuen Nutzern ein freundlicheres Terminal zu bieten.

::: tip
Zusätzlich stellt x-cmd in Termux-Umgebungen mit `m` einen knapperen Weg bereit, Befehle zu starten; `m` ist standardmäßig auf `x termux` abgebildet. Dieser Alias steht für das Wort "machine" und unterstreicht, dass du eine programmierbare, fernsteuerbare Terminal-Maschine benutzt
:::

---

## Überblick über die wichtigsten Erweiterungen von x termux

### Paketverwaltung verbessert: vereinfachte Installation

Der eingebaute Befehl `pkg` von Termux hilft dir schnell dabei, Software zu finden und zu installieren. x-cmd setzt darauf mit einer höheren Abstraktionsebene auf:

::::ul
:::li Automatische Installation von Abhängigkeiten
Wenn du einen Befehl ausführst, der noch nicht installiert ist, ruft x-cmd automatisch `pkg install` auf, statt dass du den Paketnamen selbst suchen musst
:::

:::li Strategie der Umgebungsisolation
Auf Desktop-Systemen werden Werkzeuge im Benutzerverzeichnis installiert, ohne die Systemumgebung zu verschmutzen
:::

:::li Interaktive Oberfläche zur Paketauswahl
Mit dem Befehl `m pkg` suchst und wählst du Pakete über fzf aus, was das Bedienen angenehmer macht
:::

:::li Einheitliches Verhalten über Plattformen hinweg
Ob Android, Linux oder macOS: x-cmd behält die gleiche Aufruflogik bei, sodass du auf allen Plattformen dasselbe Erlebnis hast
:::
::::

- Mit x-cmd Sprachumgebungen ausführen
```bash
x python  # Python automatisch installieren und starten
x node
```

- Visuelle Paketverwaltung mit fzf: Mit dem Befehl `m pkg` öffnest du eine interaktive Oberfläche im Terminal, in der du Termux-Pakete durchsuchen, auswählen und installieren kannst, ohne Befehle zu tippen oder komplizierte Paketnamen auswendig lernen zu müssen.
```bash
m pkg
```
![pkg_image](/de/image/mod/termux_pkg_image.webp)

---

### Softwarequellen-Spiegel schnell wechseln

Wegen der unterschiedlichen Netzwerkumgebungen kann der Zugriff auf die offizielle Termux-Softwarequelle in manchen Regionen langsam sein. In dem Fall wechselst du mit dem Befehl `termux-change-repo` zu einem regionalen Spiegel wie TUNA, USTC oder Alibaba Cloud. Mit x-cmd wählst du über `m cr` direkt und schnell die passende Spiegelquelle aus.
```bash
m cr
```

::: tip
Der Befehl bietet eine interaktive Oberfläche zur Auswahl der Spiegelquelle und sichert, aktualisiert und erneuert die Quellkonfiguration automatisch, ohne dass du Dateien von Hand bearbeiten musst
:::

![cr](/de/image/mod/termux_cr.webp)

### Systeminformations-Ansicht (Wrapper auf Basis von `getprop`)

Mit dem Android-Befehl `getprop` lassen sich Systeminformationen ansehen. Weil die Datenmenge aber sehr groß ist, wird auf dem Handy nicht alles vollständig angezeigt, was das Betrachten unpraktisch macht.

Der von x-cmd bereitgestellte Befehl `pp` macht daraus eine schönere Oberfläche und verbindet sich mit fzf, sodass du interaktiv filtern kannst. Entwickler, Terminal-Nutzer und Automatisierungsskripte können so zentrale Systemeigenschaften schnell abfragen.

1. Mit fzf die Systemeigenschaften interaktiv ansehen
```bash
m pp
```
![m_pp](/de/image/mod/termux_pp.webp)

2. Fortgeschrittene Anwendungsbeispiele
- Eigenschaften mit regulärem Ausdruck filtern (beginnend mit `sms`)
```bash
m pp ^sms
```
- Ausgabe im JSON-Format plus regulärer Ausdruck
```bash
m pp -j ^gsm
```
- Bestimmten Eigenschaftswert abfragen (etwa den SIM-Betreiber)
```bash
m pp get gsm.sim.operator.alpha
```

## Zusammenfassung: Werkzeug-Ergänzungen für ein effizienteres Termux

Mit `x termux` bekommen Termux-Nutzer auf Basis der nativen Funktionen ein freundlicheres und effizienteres Terminal-Erlebnis. Ob vereinfachte Abhängigkeitsinstallation oder interaktives Ansehen von Systeminformationen: Diese Ergänzungen sollen die Einstiegshürde senken und den Alltag effizienter machen.

**Zu den Zielgruppen gehören:**

- Nutzer, die Entwicklungs- oder Fernzugangsumgebungen schnell einrichten müssen
- Betriebsleute, die im Alltag Skripte ausführen und sich von unterwegs mit Servern verbinden
- Einsteiger, die das interaktive Erlebnis verbessern und manuelle Konfiguration vermeiden wollen

`x termux` ändert nichts an der grundlegenden Struktur von Termux, sondern ist eine funktionale Ergänzung, die in den meisten Umgebungen ohne Root funktioniert und dir hilft, Android-Geräte leichter als portable Terminals zu nutzen.

Mehr Infos und Unterstützung findest du auf [x-cmd.com](https://x-cmd.com).
