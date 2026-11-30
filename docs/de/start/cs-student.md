---
url: /de/start/cs-student.md
---

# Einstiegsguide für Informatik-Enthusiasten

## Warum die Kommandozeile nutzen

::::ul
:::li Verschiedene Fähigkeiten zusammenführen
Wenn du lange Zeit nur eine Sache machen musst, reicht die grafische Oberfläche des jeweiligen Programms. Wenn es aber um mehrere Dinge geht:

Zum Beispiel musst du während der Entwicklung für Tests die Domain bei Alibaba Cloud DNS auf einen Testserver von Tencent Cloud zeigen lassen. Du kannst zwei Webseiten einzeln öffnen, dich anmelden, die passenden Seiten suchen und dann einstellen.

Wenn du mit der Kommandozeile vertraut bist, kannst du die IP des Testservers direkt mit einem Befehl abfragen, die Domain-Auflösung mit einem zweiten Befehl setzen und mit einem dritten prüfen, ob die Domain-Auflösung wirkt
:::

:::li Befehle als Code
Wenn sie einmal richtig geschrieben sind, lassen sie sich im Grunde in verschiedene Umgebungen übertragen:

- Eine Reihe von Befehlen lässt sich zu Skripten zusammenfassen
- Mit Thanos' Infinity Gauntlet als Analogie: Jeder Befehl ist ein Edelstein, die Infinity Gauntlet ist x-cmd. Der Unterschied: x-cmd holt sich die Edelsteine über den eingebauten Paketmanager auch automatisch
:::
::::

## Warum x-cmd nutzen

x-cmd ist das Ergebnis der Erfahrung, die in über Jahren Arbeit gesammelt wurde, mit diesen Zielen:

::::ul
:::li Schnelles Reagieren über Umgebungen hinweg
In verschiedenen Phasen müssen Ingenieure schnell auf Entwicklungs-, Deployment-, Debugging- und Betriebsanforderungen in sehr unterschiedlichen Umgebungen reagieren:

- **Unterschiedliche Systeme**: macOS als Entwicklungsumgebung, Ubuntu-Server, alpine Container-Images, Windows für Vor-Ort-Demos
- **Unterschiedliche Shells**: zsh als Entwicklungsumgebung, bash auf Servern, viele Container (Typ alpine) können nur ash
- **Container-Umgebungen**: Container-Systeme sind generell schlanker. Zwar schaut man am besten über Logs und Container-Monitoring-Tools nach, aber wenn ein Problem auftritt, reichen Logs nie aus — manchmal muss man sich trotzdem in Container einloggen, um zu debuggen
- **Kein externes Netz**: Server stehen in internen Netzen
- **Unterschiedliche regionale Netze**: Server in Alibaba Cloud China, Entwicklungsumgebung bei AWS international
- **Umgebung ohne Root-Rechte**: Auf Kundenservern muss jede Änderung auf Systemebene genau abgewogen werden; ein `apt install`, das Abhängigkeits-Updates auslöst und einen Crash verursacht, hätte unakzeptable Folgen
:::

:::li Schnelles Ausrollen von Skripten
Manche Skripte müssen schnell in verschiedenen Umgebungen bereitgestellt werden:

- Diese Skripte sind ein klassisches »Hühnerbein« (jīlèi – wörtlich ein Hühnerbein: geschmacklos, aber wegzuwerfen wäre Verschwendung). Einen Release-Prozess zu durchlaufen ist übertrieben und kostet viel Verwaltungsaufwand, aber man braucht einen Weg, sie schnell auf verschiedenen Computern zu nutzen
- Auch wenn es nicht wichtig scheint, kann es im entscheidenden Moment treffsicher helfen, wie Huang Yaoshi mit seiner »Flicking Finger Divine Skill« (tánzhǐ shéntōng)
- Außerdem lassen sie sich trotzdem nicht veröffentlichen
:::
::::

## Jetzt legen wir los

Für das beste Erlebnis wird Linux/Mac empfohlen; unter Windows am besten WSL. Mit git-bash gibt es einen gewissen Effizienzverlust.

```bash
# Installieren
eval "$(curl https://get.x-cmd.com)"
```

Da alle gerade erst mit der Kommandozeile anfangen, wird das Tutorial stärker auf Interaktion setzen und AI ausgiebig zum Erkunden einsetzen.

## Grundlegende Nutzung

### Zuerst ein Spiel spielen

Bevor es losgeht, ein paar Runden Tetris:

```bash
x shtris
```

## Zurück zum Thema — die Paketverwaltung von x-cmd

x-cmd erledigt viele Funktionen intern mit Shell und awk, aber viele Funktionen brauchen Open-Source-Pakete von Dritten. Dafür bringt x-cmd einen Paketmanager mit, der 536 leistungsfähige moderne Kommandozeilenwerkzeuge enthält. Anders als shtris, das Shell nutzt, sind die meisten Pakete Binärwerkzeuge.

Zum Beispiel Kommandozeilenwerkzeuge, um die aktuelle Festplatte zu prüfen:

```bash
x yazi  # Dateimanager
x duf   # Aktuelle Festplatte prüfen, moderne Alternative zu du
x dust  # Alternative zur systems-eigenen du, um Dateien zu betrachten
x smart # Festplatten-Hardware-Daten auslesen
```

Mehr dazu unter [pkg](/de/pkg/.md)

## Das vorrangige Ziel des x-cmd-Paketmanagers — Schnelles Installieren und Verwalten von Skript-Engines

x-cmd kann Laufzeiten verschiedener Entwicklungssprachen installieren, umschalten und verwalten:

```bash
x env use node=v20.11.1
node -v

x env use node=v19.9.0
node -v
```

Dieses Werkzeug wurde nicht von x-cmd erfunden; bei der Entwicklung mit Java wurde sdkman zur Verwaltung genutzt, bei der Entwicklung mit node/typescript nvm.

Auf dieser Basis kann x-cmd Code schnell ausführen:

```bash
x python -c 'print("hello x-cmd")'

x node -e 'console.log("hello x-cmd")'
```

Für den Alltag ist es unbequem, Funktionalität in posix shell und awk umzusetzen; gängige Skript-Engines wie python/js/lua sind die bessere Wahl.

:::details Warum x-cmd mit sh/awk implementiert ist {open}
1. Minimale Startzeit — das war der Grund, die node-Implementierung aufzugeben
2. Shell und awk gibt es in allen posix-Umgebungen
3. Binärimplementierungen sind beim Deployment intransparent; sh/awk-Skripte selbst können für erfahrene Nutzer auf der Zielmaschine zu einem schnellen Referenzhandbuch werden

x-cmd hat frühe Versuche mit typescript/golang/rust/bash gemacht; aus den genannten Gründen wurden auf sh/awk viele Hürden überwunden. Die Philosophie und das Design von posix shell/awk prägen die Form von x-cmd.
:::

## LLM

Während der x-cmd-Entwicklung tauchte LLM plötzlich als sehr wichtig auf — LLM wurde zum mächtigsten Edelstein in der Infinity Gauntlet von x-cmd.

Öffentliche LLM-CLIs und lokale LLM-Anwendungsmodule wurden früh bereitgestellt, aber nicht sofort veröffentlicht, weil wir über die Integration nachdachten und sie erprobten und dabei den passendsten Einsatz für Kommandozeilen-Szenarien suchten.

Aktuell empfiehlt sich zuerst gemini pro, weil die kostenlose Version weniger Einschränkungen hat. Siehe [gemini](/de/mod/gemini.md)

Für gemini musst du einen Access-Key beantragen.

gemini konfigurieren:

```bash
x gemini --cfg init
```

Chat ausprobieren:

```bash
# Chat ausprobieren
@gemini wie sehe ich die Zeit in der Kommandozeile

# Co ausprobieren
, was ist mein aktueller Benutzer
```
