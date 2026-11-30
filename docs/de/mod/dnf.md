---
url: /de/mod/dnf.md
---
# x dnf

dnf-Befehlsverbesserungen

## Beispiele

Die interaktive App verwenden, um alle verfügbaren Pakete zu durchsuchen

```sh
x dnf
```

Die Spiegelquelle von dnf auf den Aliyun-Spiegelserver setzen

```sh
x dnf mirror set ali
```

Die verfügbaren Spiegelquellen auflisten

```sh
x dnf mirror ls
```

curl mit dnf installieren

```sh
x dnf install curl
```

Den von dnf verwendeten Proxy festlegen

```sh
x dnf proxy use http://127.0.0.0:8888
```
## Einführung



Ziel des dnf-Moduls ist es, das Erlebnis beim Gebrauch von dnf auf der Kommandozeile zu verbessern. Das zeigt sich vor allem in den folgenden Punkten:


1. Interaktive Oberfläche:
    - Es stellt systemgestützte interaktive Listen zur Installation von Softwarepaketen bereit, was das Suchen nach Paketen erleichtert und Tippfehler reduziert.
    - Für ausgewählte Pakete kannst du zwischen Installation, Neuinstallation, Anzeige von Informationen und weiteren Aktionen wählen.
2. Wechsel der Spiegelquelle: Mit dem Befehl `dnf mirror` lassen sich passende dnf-Spiegelquellen schnell austauschen, was den umständlichen Konfigurationsprozess vereinfacht und dadurch die Downloadgeschwindigkeit der Pakete erhöht. (Derzeit werden nur Fedora und CentOS unterstützt, für weitere Distributionen sind Pläne vorhanden).
3. Nutzung eines Proxys: Der Befehl proxy gibt dir mehr Flexibilität bei der Verwaltung der dnf-Proxy-Einstellungen.
4. Befehle, die Root-Rechte benötigen, haben wir mit dem sudo-Modul gekapselt. Dadurch entfällt das sudo-Präfix und alle Befehle folgen einheitlich dem Format `x dnf {subcmd}`. Nicht-Root-Nutzer müssen beim Ausführen dieser Befehle natürlich weiterhin das sudo-Passwort eingeben.

## Verwendung

```sh
x dnf [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert `dnf`-Unterbefehle oder -Optionen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x dnf fz](/de/mod/dnf/fz.md) | fzf als interaktive Benutzeroberfläche verwenden, um die zu installierenden Anwendungen auszuwählen |
| [x dnf install](/de/mod/dnf/install.md) | Anwendungen mit dnf installieren |
| [x dnf mirror](/de/mod/dnf/mirror.md) | Den dnf-Spiegel für Debian/Ubuntu festlegen |
| [x dnf proxy](/de/mod/dnf/proxy.md) | Den aktuell von dnf verwendeten Proxy anzeigen oder ändern |
