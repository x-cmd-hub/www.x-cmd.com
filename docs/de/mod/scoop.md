---
url: /de/mod/scoop.md
---
# x scoop

Erweitertes Modul auf Basis von scoop, das automatische Downloads, effiziente Suche, Spiegelbeschleunigung und Befehlsvervollständigung für eine nahtlose Shell-Integration bietet

## Beispiele

Installierte Software auflisten

```sh
x scoop ls/list
```

aria2 aktivieren, um Pakete mit mehreren Threads herunterzuladen

```sh
x scoop aria2 enable
```

Detaillierte Informationen zu Telegram anzeigen

```sh
x scoop info telegram --verbose
```

Lokalen Cache nicht verwenden und die neueste Version von Telegram erneut aus der Remote-Quelle herunterladen

```sh
x scoop install telegram --no-cache
```

Die derzeit verfügbaren Buckets anzeigen

```sh
x scoop bucket list
```

Bekannten Bucket hinzufügen

```sh
x scoop bucket add <bucket>
```

Einen Bucket von Drittanbietern hinzufügen

```sh
x scoop bucket add <name> <repo>
```

Aus einem Bucket von Drittanbietern herunterladen

```sh
x scoop install <bucket name>/<app_name>
```

Native Proxy-Befehle verwenden

```sh
x scoop config proxy 127.0.0.0:8888
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x scoop qs](/de/mod/scoop/qs.md) | Verwende scoop-search, um schnell verfügbare Anwendungen zu finden. |
| [x scoop aria2](/de/mod/scoop/aria2.md) | aria2 aktivieren/deaktivieren |
| [x scoop config](/de/mod/scoop/config.md) | Konfigurationswerte abrufen oder festlegen |
| [x scoop proxy](/de/mod/scoop/proxy.md) | Einen Proxy über das x-cmd-Proxy-Modul verwenden |
| [x scoop mirror](/de/mod/scoop/mirror.md) | Den aktuell von Scoop verwendeten Spiegel anzeigen oder ändern |
| [x scoop ls](/de/mod/scoop/ls.md) | Installierte Anwendungen auflisten |
| [x scoop la](/de/mod/scoop/la.md) | Alle installierbaren Programme auflisten |
| [x scoop ddgo](/de/mod/scoop/ddgo.md) | DuckDuckGo verwenden, um relevante Informationen auf github.com/ScoopInstaller zu suchen |
| [x scoop ddgoai](/de/mod/scoop/ddgoai.md) | Mit DuckDuckGo und dem KI-Modul relevante Informationen von github.com/ScoopInstaller zusammenfassen und filtern |
| [x scoop --](/de/mod/scoop/--.md) | Den nativen scoop-Befehl ausführen |
