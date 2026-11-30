---
url: /de/mod/mistral/--cfg.md
---
# x mistral --cfg

Konfigurationseinträge wie apikey usw. verwalten

## Beispiele

Das Standardmodell auf mistral-small setzen.

```sh
x mistral --cfg model="mistral-small"
```

Die aktuelle Konfiguration des mistral-Moduls ausgeben.

```sh
x mistral --cfg cat
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mistral --cfg cat](#x-mistral-cfg-cat) | Konfigurationseintrag ausgeben |
| [x mistral --cfg apikey=](#x-mistral-cfg-apikey) | apikey |
| [x mistral --cfg model=](#x-mistral-cfg-model) | Modellauswahl（Standard mistral-pro） |
| [x mistral --cfg maxtoken=](#x-mistral-cfg-maxtoken) | Maximale Token-Anzahl festlegen, nicht erforderlich |
| [x mistral --cfg set](#x-mistral-cfg-set) | Mistral-Konfiguration einstellen |
| [x mistral --cfg rm](#x-mistral-cfg-rm) | Angegebenen Konfigurationseintrag entfernen |


### x mistral --cfg cat

Konfigurationseintrag ausgeben


- **Verwendung**:

```sh
x mistral --cfg cat
```

### x mistral --cfg apikey=

apikey


- **Verwendung**:

```sh
x mistral --cfg apikey=
```

### x mistral --cfg model=

Modellauswahl（Standard mistral-pro）


- **Verwendung**:

```sh
x mistral --cfg model=
```

### x mistral --cfg maxtoken=

Maximale Token-Anzahl festlegen, nicht erforderlich


- **Verwendung**:

```sh
x mistral --cfg maxtoken=
```

### x mistral --cfg set

Mistral-Konfiguration einstellen


- **Verwendung**:

```sh
x mistral --cfg set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mistral --cfg set apikey=](#x-mistral-cfg-set-apikey) | apikey |
| [x mistral --cfg set model=](#x-mistral-cfg-set-model) | Modellauswahl（Standard mistral-pro） |
| [x mistral --cfg set maxtoken=](#x-mistral-cfg-set-maxtoken) | Maximale Token-Anzahl festlegen, nicht erforderlich |


### x mistral --cfg set apikey=

apikey


- **Verwendung**:

```sh
x mistral --cfg set apikey=
```

### x mistral --cfg set model=

Modellauswahl（Standard mistral-pro）


- **Verwendung**:

```sh
x mistral --cfg set model=
```

### x mistral --cfg set maxtoken=

Maximale Token-Anzahl festlegen, nicht erforderlich


- **Verwendung**:

```sh
x mistral --cfg set maxtoken=
```

### x mistral --cfg rm

Angegebenen Konfigurationseintrag entfernen


- **Verwendung**:

```sh
x mistral --cfg rm
```