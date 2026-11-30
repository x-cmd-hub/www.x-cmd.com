---
url: /de/mod/apk.md
---
# x apk

Alpine Package Keeper (apk) Befehlsverbesserungswerkzeug.

Bietet interaktive Benutzeroberfläche, Spiegelverwaltung, Proxy-Einstellungen, Schwachstellen-Scanning und mehr.

## Beispiele

Die interaktive App verwenden, um alle verfügbaren Pakete zu durchsuchen

```sh
x apk
```

Den apk-Spiegel auf den TUNA-Spiegel der Tsinghua-Universität setzen

```sh
x apk mirror set tuna
```

Verfügbare Spiegelquellen auflisten

```sh
x apk mirror ls
```

curl mit apk installieren

```sh
x apk install curl
```

OSV-Scanner verwenden, um vorhandene Schwachstellen in den Abhängigkeiten installierter Softwarepakete zu überprüfen

```sh
x apk osv
```

Liste der verfügbaren Pakete aktualisieren

```sh
x apk update
```

## Verwendung

```sh
x apk [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert `apk`-Unterbefehle oder -Optionen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x apk osv](/de/mod/apk/osv.md) | OSV-Scanner verwenden, um vorhandene Schwachstellen in den Abhängigkeiten installierter Softwarepakete zu überprüfen |
| [x apk mirror](/de/mod/apk/mirror.md) | apk-Spiegel für debian/ubuntu einrichten |
| [x apk proxy](/de/mod/apk/proxy.md) | Den aktuell von apk verwendeten Proxy anzeigen oder ändern |
| [x apk install](/de/mod/apk/install.md) | Softwarewerkzeuge installieren (in einer interaktiven Umgebung wird standardmäßig die interaktive APP verwendet) |
| [x apk fz](/de/mod/apk/fz.md) | fzf als interaktive Benutzeroberfläche verwenden, um die zu installierenden Anwendungen auszuwählen |
| [x apk ls](/de/mod/apk/ls.md) | Installierte Software auflisten |
| [x apk la](/de/mod/apk/la.md) | Installierbare Software auflisten |
