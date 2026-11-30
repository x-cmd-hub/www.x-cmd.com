---
url: /de/mod/crush.md
---
# x crush

crush ist ein KI-gestützter Assistent, den das Charm-Team in Go entwickelt hat und der Entwickler bei der Codeanalyse, der LSP-Integration und dialogbasierten Interaktionen direkt im Terminal unterstützen soll.

Er bietet kontextbezogene Codevorschläge, Erklärungen und Erkenntnisse und ist damit ein wertvolles Werkzeug, um lokale Entwicklungsabläufe zu rationalisieren.

Projekt: https://github.com/charmbracelet/crush


::: tip
Die von x gemini und x openai gesetzten API-Schlüssel werden über die Umgebungsvariablen OPENAI_API_KEY und GEMINI_API_KEY an crush übergeben.
:::


## Beispiele

Im interaktiven Modus starten

```sh
x crush
```

Mit Debug-Protokollierung starten

```sh
x crush -d
```

In einem bestimmten Verzeichnis mit Debug-Protokollierung starten

```sh
x crush -d -c /path/to/project
```

Eine einzelne nicht-interaktive Anweisung ausführen

```sh
x crush run "Explain the use of context in Go"
```

Im Gefahrenmodus starten (alle Berechtigungen automatisch akzeptieren)

```sh
x crush -y
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x crush init](#x-crush-init) | Die Konfiguration des crush-Moduls über interaktive Abfragen initialisieren |
| [x crush cfg](#x-crush-cfg) | Konfigurationsdateien und Einstellungen des crush-Moduls verwalten |
| [x crush cur](#x-crush-cur) | Standardwerte der aktuellen crush-Sitzung verwalten |


### x crush init

Die Konfiguration des crush-Moduls über interaktive Abfragen initialisieren


- **Verwendung**:

```sh
x crush init|--init
```

### x crush cfg

Konfigurationsdateien und Einstellungen des crush-Moduls verwalten



::: info
- proxy: Netzwerk-Proxy für API-Anfragen einrichten
:::


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x crush cfg clear](#x-crush-cfg-clear) | Alle Sitzungsstandardwerte löschen und zu den Standardwerten der Konfigurationsdatei zurückkehren |
| [x crush cfg cat](#x-crush-cfg-cat) | Alle aktuellen Standardwerte der Sitzung anzeigen |
| [x crush cfg set](#x-crush-cfg-set) | Standardwerte für die aktuelle crush-Sitzung festlegen, die vom Modul verwendet wird |


### x crush cfg clear

Alle Sitzungsstandardwerte löschen und zu den Standardwerten der Konfigurationsdatei zurückkehren


- **Verwendung**:

```sh
x crush cfg|--cfg clear
```

### x crush cfg cat

Alle aktuellen Standardwerte der Sitzung anzeigen


- **Verwendung**:

```sh
x crush cfg|--cfg cat
```

### x crush cfg set

Standardwerte für die aktuelle crush-Sitzung festlegen, die vom Modul verwendet wird


- **Verwendung**:

```sh
x crush cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `proxy=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x crush cfg set proxy=](#x-crush-cfg-set-proxy) | Proxy festlegen |


### x crush cfg set proxy=

Proxy festlegen


- **Verwendung**:

```sh
x crush cfg|--cfg set proxy=
```

### x crush cur

Standardwerte der aktuellen crush-Sitzung verwalten



::: info
- proxy: Netzwerk-Proxy für API-Anfragen einrichten
:::


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x crush cur set](#x-crush-cur-set) | Standardwerte für die aktuelle crush-Sitzung festlegen, die vom Modul verwendet wird |


### x crush cur set

Standardwerte für die aktuelle crush-Sitzung festlegen, die vom Modul verwendet wird


- **Verwendung**:

```sh
x crush cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `proxy=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x crush cur set proxy=](#x-crush-cur-set-proxy) | Proxy festlegen |


### x crush cur set proxy=

Proxy festlegen


- **Verwendung**:

```sh
x crush cur|--cur set proxy=
```