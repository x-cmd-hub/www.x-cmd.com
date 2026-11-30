---
url: /de/mod/openai/--cfg.md
---
# x openai --cfg

Konfigurationselemente wie API-Schlüssel, Standard-Proxy und mehr verwalten


::: info
- apikey: Den OpenAI-API-Schlüssel festlegen
- model: Das OpenAI-Modell festlegen
- maxtoken: Die maximale Anzahl Token für GPT festlegen (optional)
- proxy: Den Netzwerk-Proxy für API-Anfragen festlegen
:::


## Beispiele

Das Standardmodell auf gpt-5.1 setzen.

```sh
x openai --cfg model="gpt-5.1"
```

Die aktuelle Konfiguration des openai-Moduls ausgeben.

```sh
x openai --cfg cat
```

## Verwendung

```sh
x openai --cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x openai --cfg clear](#x-openai-cfg-clear) | Alle Standardeinstellungen der aktuellen Sitzung löschen und die Standardwerte aus der Konfiguration wiederherstellen |
| [x openai --cfg cat](#x-openai-cfg-cat) | Alle aktuellen Werte der Sitzung auflisten |


### x openai --cfg clear

Alle Standardeinstellungen der aktuellen Sitzung löschen und die Standardwerte aus der Konfiguration wiederherstellen


- **Verwendung**:

```sh
x openai --cfg clear
```

### x openai --cfg cat

Alle aktuellen Werte der Sitzung auflisten


- **Verwendung**:

```sh
x openai --cfg cat
```