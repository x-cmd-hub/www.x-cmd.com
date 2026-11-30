---
url: /de/mod/gemini/--cfg.md
---
# x gemini --cfg

Konfigurationselemente wie apikey usw. verwalten


::: info
- apikey: API-Schlüssel für den Gemini-Schlüssel einrichten
- model: Das Modell von Gemini AI festlegen
- temperature: Die Zufälligkeit der Gemini-Textgenerierung einstellen
- proxy: Den Netzwerk-Proxy für API-Anfragen einrichten
:::


## Beispiele

Standardmodell auf gemini-3-pro-preview setzen.

```sh
x gemini --cfg model="gemini-3-pro-preview"
```

Aktuelle Konfiguration des gemini-Moduls ausgeben.

```sh
x gemini --cfg cat
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gemini --cfg cat](#x-gemini-cfg-cat) | Konfigurationselement ausgeben |
| [x gemini --cfg apikey=](#x-gemini-cfg-apikey) | apikey |
| [x gemini --cfg model=](#x-gemini-cfg-model) | Modell auswählen |
| [x gemini --cfg proxy=](#x-gemini-cfg-proxy) | Proxy einstellen |
| [x gemini --cfg endpoint=](#x-gemini-cfg-endpoint) | API-Endpunkt. [Standard: https://generativelanguage.googleapis.com] |
| [x gemini --cfg set](#x-gemini-cfg-set) | Gemini-Konfiguration einstellen |
| [x gemini --cfg rm](#x-gemini-cfg-rm) | Angegebenes Konfigurationselement entfernen |


### x gemini --cfg cat

Konfigurationselement ausgeben


- **Verwendung**:

```sh
x gemini --cfg cat
```

### x gemini --cfg apikey=

apikey


- **Verwendung**:

```sh
x gemini --cfg apikey=
```

### x gemini --cfg model=

Modell auswählen


- **Verwendung**:

```sh
x gemini --cfg model=
```

### x gemini --cfg proxy=

Proxy einstellen


- **Verwendung**:

```sh
x gemini --cfg proxy=
```

### x gemini --cfg endpoint=

API-Endpunkt. [Standard: https://generativelanguage.googleapis.com]


- **Verwendung**:

```sh
x gemini --cfg endpoint=
```

### x gemini --cfg set

Gemini-Konfiguration einstellen


- **Verwendung**:

```sh
x gemini --cfg set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy` &#124; `endpoint=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gemini --cfg set apikey=](#x-gemini-cfg-set-apikey) | Persönliches Zugriffstoken |
| [x gemini --cfg set model=](#x-gemini-cfg-set-model) | Modell auswählen |
| [x gemini --cfg set proxy=](#x-gemini-cfg-set-proxy) | Proxy-Konfiguration |
| [x gemini --cfg set endpoint=](#x-gemini-cfg-set-endpoint) | API-Endpunkt. [Standard: https://generativelanguage.googleapis.com] |


### x gemini --cfg set apikey=

Persönliches Zugriffstoken


- **Verwendung**:

```sh
x gemini --cfg set apikey=
```

### x gemini --cfg set model=

Modell auswählen


- **Verwendung**:

```sh
x gemini --cfg set model=
```

### x gemini --cfg set proxy=

Proxy-Konfiguration


- **Verwendung**:

```sh
x gemini --cfg set proxy=
```

### x gemini --cfg set endpoint=

API-Endpunkt. [Standard: https://generativelanguage.googleapis.com]


- **Verwendung**:

```sh
x gemini --cfg set endpoint=
```

### x gemini --cfg rm

Angegebenes Konfigurationselement entfernen


- **Verwendung**:

```sh
x gemini --cfg rm
```