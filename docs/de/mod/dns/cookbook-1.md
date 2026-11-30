---
url: /de/mod/dns/cookbook-1.md
---

# x dns - DNS-Manager (Domain Name System)

Das Modul `x dns` stellt eine Reihe praktischer Kommandozeilenwerkzeuge bereit, mit denen du deine DNS-Konfiguration (Domain Name System) verwaltest. Mit einfachen Befehlen kannst du die aktuelle DNS-Konfiguration ansehen, verfügbare DNS-Adressen auflisten und den DNS-Cache aktualisieren.

## Aktuelle DNS-Konfiguration ansehen

Mit `x dns` oder `x dns current` siehst du dir schnell die aktuelle DNS-Konfiguration deines Systems an:

```bash
x dns
```

Oder

```bash
x dns current
```

Dieser Befehl zeigt Informationen wie die DNS-Serveradressen, die dein System gerade nutzt.


## Verfügbare DNS-Adressen auflisten

Mit `x dns ls` listest du alle im System verfügbaren DNS-Adressen auf:

```bash
x dns ls
```

Dieser Befehl zeigt die Ergebnisse standardmäßig als Tabelle. Mit den folgenden Parametern kannst du sie in anderen Formaten ausgeben:

::::ul
:::: li `--json`: Ergebnisse im JSON-Format ausgeben.
:::: li `--yml`: Ergebnisse im YAML-Format ausgeben.
:::: li `--csv`: Ergebnisse im CSV-Format ausgeben.
::::

Beispielsweise, um die Ergebnisse im JSON-Format auszugeben:

```bash
x dns ls --json
```

::: tip
Der Parameter `--json` erleichtert es, die Ergebnisse in Skripten weiterzuverarbeiten.
:::


::::
::::
::::

## DNS-Cache aktualisieren

Mit `x dns refresh` aktualisierst du den DNS-Cache des Systems:

```bash
x dns refresh
```

So stellt dein System sicher, dass die aktuellsten DNS-Einträge verwendet werden.


## DNS-Konfiguration setzen (TODO)

Der Befehl `x dns set` wird aktuell entwickelt. Künftige Versionen werden die Funktion zum Setzen der DNS-Konfiguration unterstützen.


## Weitere Informationen

Besuche unsere Homepage für weitere Informationen: [https://x-cmd.com](https://x-cmd.com)


## Beispiele

Hier sind einige Beispiele für `x dns`-Befehle und ihre Ausgabe (die Ausgabe kann je nach System variieren):

**(Angenommen, das System verwendet derzeit 8.8.8.8 und 8.8.4.4 als DNS-Server)**

**`x dns` oder `x dns current`:**

```
Current DNS Servers:
  8.8.8.8
  8.8.4.4
```

**`x dns ls`:**

```
+-----------------+-----------------+
| Name            | Address          |
+-----------------+-----------------+
| Google Public DNS | 8.8.8.8         |
| Google Public DNS | 8.8.4.4         |
| ...             | ...              |
+-----------------+-----------------+
```

**`x dns ls --json`:**

```json
[
  {
    "Name": "Google Public DNS",
    "Address": "8.8.8.8"
  },
  {
    "Name": "Google Public DNS",
    "Address": "8.8.4.4"
  },
  // ...
]
```


**(Hinweis: Die Beispielausgaben oben dienen nur als Referenz. Die tatsächliche Ausgabe kann je nach Systemkonfiguration abweichen.)**
