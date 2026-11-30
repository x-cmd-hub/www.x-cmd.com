---
url: /de/mod/apt.md
---
# x apt

Debian/Ubuntu apt-Befehlsverbesserungswerkzeug.

Bietet interaktive Benutzeroberfläche, Spiegelserver-Verwaltung, Proxy-Einstellungen,

Schwachstellenscanning und vieles mehr.

Kapselt Befehle, die sudo-Rechte erfordern, um ein einheitliches Format `x apt <subcmd>` zu gewährleisten.

## Beispiele

Die interaktive App verwenden, um alle verfügbaren Pakete zu durchsuchen

```sh
x apt
```

apt-Spiegelquelle auf den TUNA-Spiegel der Tsinghua-Universität setzen

```sh
x apt mirror set tuna
```

Verfügbare Spiegelquellen auflisten

```sh
x apt mirror ls
```

curl mit apt installieren

```sh
x apt install curl
```

OSV-Scanner verwenden, um vorhandene Schwachstellen in den Abhängigkeiten installierter Softwarepakete zu prüfen

```sh
x apt osv
```

Liste verfügbarer Pakete aktualisieren

```sh
x apt update
```

## Verwendung

```sh
x apt [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | erweitert `apt`-Unterbefehle oder -Optionen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x apt osv](/de/mod/apt/osv.md) | OSV-Scanner verwenden, um vorhandene Schwachstellen in den Abhängigkeiten installierter Softwarepakete zu prüfen |
| [x apt mirror](/de/mod/apt/mirror.md) | apt-Spiegel für Debian/Ubuntu einstellen |
| [x apt proxy](/de/mod/apt/proxy.md) | Den aktuell für apt verwendeten Proxy anzeigen oder ändern |
| [x apt fz](/de/mod/apt/fz.md) | fzf als interaktive Benutzeroberfläche verwenden, um die zu installierenden Anwendungen auszuwählen |
| [x apt install](/de/mod/apt/install.md) | Software oder Anwendungen installieren |
| [x apt ls](/de/mod/apt/ls.md) | Installierte Software auflisten |
| [x apt la](/de/mod/apt/la.md) | Installierbare Software auflisten, entspricht `x apt ls -A` |
