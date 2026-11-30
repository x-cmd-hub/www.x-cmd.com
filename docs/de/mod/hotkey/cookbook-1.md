---
url: /de/mod/hotkey/cookbook-1.md
---

# Befehle nicht im Griff? Drücke Ctrl+X und lass die KI helfen

Kennst du das? Beim Tippen von Befehlen im Terminal landest du dauernd in Situationen wie diesen:

- Sind die Argumente eines Befehls zu komplex, um sie dir zu merken?
- Verursacht ein Tippfehler seitenweise Fehlermeldungen, und du weißt nicht, was falsch ist?
- Hast du eine halbe Stunde Google durchsucht und bist immer noch nicht sicher, wie die richtige Syntax aussieht?

**Drücke Ctrl+X und lass die KI helfen!** Das ist die KI-Assistenten-Funktion von x-cmd im Terminal. Du drückst einfach eine Taste, beschreibst, was du brauchst, und die KI gibt dir den richtigen Befehl.

## Schnellstart

```bash
# KI-Assistenten konfigurieren
x hotkey co init

# KI-Assistenten an die Taste Ctrl+X binden
x hotkey use co
```

Nach der Aktivierung **drücke Ctrl+X immer dann, wenn dir ein Befehlsfehler begegnet oder du nicht weißt, wie du einen Befehl schreiben sollst**.

## Anwendungsfälle

### Szenario 1: Der Befehl will nicht in den Kopf

Du willst Dateien löschen, die vor drei Tagen geändert wurden, aber du weißt die Parameter von `find` nicht mehr. Drücke **Ctrl+X**, um den KI-Assistenten zu rufen, und tippe deine Anfrage ein:

```
🤖: Ich will Dateien löschen, die vor drei Tagen geändert wurden
```

Die KI liefert dir sofort den richtigen Befehl:

```bash
find . -mtime +3 -type f -exec rm {} \;
```

### Szenario 2: Fehlermeldungen verstehst du nicht

Du führst einen `docker`-Befehl aus und bekommst seitenweise englische Fehlermeldungen, die dich überfordern:

```
$ docker run nginx
docker: Error response from daemon: driver failed programming external connectivity on endpoint web:
Error starting userland proxy: listen tcp4 0.0.0.0:80: bind: address already in use.
```

Drücke **Ctrl+X**, um die KI zu rufen, und füge die Fehlermeldung ein:

```
🤖: Was bedeutet dieser Fehler? Wie behebe ich ihn?
```

Die KI analysiert sofort die Ursache und liefert eine Lösung:

```
Port 80 ist belegt. Beende den Prozess, der ihn belegt, oder nimm einen anderen Port:
docker run -p 8080:80 nginx
```

**Du musst Fehlermeldungen nicht mehr zum Googlen kopieren!**

### Szenario 3: Befehle über Plattformgrenzen hinweg

Du nutzt im Büro macOS und zu Hause einen Linux-Server – manche Befehlsparameter unterscheiden sich:

```
$ tar -I pigz -cf archive.tar.gz folder/
tar: unrecognized option '-I'
```

Drücke **Ctrl+X**, um die KI zu rufen, und beschreibe dein Problem:

```
🤖: Warum funktioniert dieser Befehl unter macOS nicht?
```

Die KI erkennt, dass du unter macOS arbeitest, und nennt eine kompatible Alternative:

```
Unter macOS gibt es kein pigz. Nimm stattdessen das eingebaute gzip:
tar -czvf archive.tar.gz folder/
```

## Vergleich mit der Browser-Suche

| Szenario | Browser-Suche | Ctrl+X |
|----------|---------------|--------------|
| Befehlssyntax nachschlagen | Nach "linux dateien löschen die vor 3 tagen geändert wurden" suchen, n Ergebnisse durchscrollen und vergleichen, welcher passt | Dein Bedarf beschreiben, die KI gibt dir direkt die Antwort |
| Fehler beheben | Fehler kopieren → in die Suche einfügen → Blog finden → Lösungen vergleichen | Fehler an die KI kleben → Lösung sofort |
| Parameter-Nutzung prüfen | Nach "tar befehl parameter" suchen → lange man-Seiten lesen | Die KI fragen → einfache Erklärung |

**Effizienzgewinn:**

- Kein Wechseln zwischen Fenstern (Browser ↔ Terminal)
- Keine Werbung und kein Spam, durch den du scrollen musst
- Die KI kennt dein System und gibt dadurch genauere Antworten

## Häufige Fragen

### Q: Ctrl+X tut nichts?

- Führe zuerst `x hotkey use co` aus, um die Funktion zu aktivieren
- Bash 3.x verlangt zweimaliges Ctrl+X, Bash 4.x/Zsh nur einmal
- Stelle sicher, dass du Bash oder Zsh benutzt

### Q: Muss ich einen API-Key konfigurieren?

Ja. Beim ersten Mal wirst du durch die Konfiguration des API-Keys eines KI-Anbieters (OpenAI, Claude usw.) geführt.

### Q: Welche KI-Anbieter werden unterstützt?

Die wichtigsten KI-Dienste werden unterstützt: OpenAI, Claude, DeepSeek, Gemini, Tongyi Qianwen und mehr.
