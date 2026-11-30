---
url: /de/mod/moonshot/--cfg.md
---
# x moonshot --cfg

Konfigurationselemente wie apikey usw. verwalten

## Beispiele

Das Standardmodell auf kimi-k2-0711-preview setzen.

```sh
x moonshot --cfg model="kimi-k2-0711-preview "
```

Die aktuelle Konfiguration des moonshot-Moduls ausgeben.

```sh
x moonshot --cfg cat
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x moonshot --cfg cat](#x-moonshot-cfg-cat) | Konfigurationselement ausgeben |
| [x moonshot --cfg apikey=](#x-moonshot-cfg-apikey) | apikey |
| [x moonshot --cfg model=](#x-moonshot-cfg-model) | Modellauswahl (Standard kimi-latest) |
| [x moonshot --cfg maxtoken=](#x-moonshot-cfg-maxtoken) | Maximale Token-Anzahl festlegen, nicht erforderlich |
| [x moonshot --cfg set](#x-moonshot-cfg-set) | Moonshot-Konfiguration festlegen |
| [x moonshot --cfg rm](#x-moonshot-cfg-rm) | Angegebenes Konfigurationselement entfernen |


### x moonshot --cfg cat

Konfigurationselement ausgeben


- **Verwendung**:

```sh
x moonshot --cfg|cfg cat
```

### x moonshot --cfg apikey=

apikey


- **Verwendung**:

```sh
x moonshot --cfg|cfg apikey=
```

### x moonshot --cfg model=

Modellauswahl (Standard kimi-latest)


- **Verwendung**:

```sh
x moonshot --cfg|cfg model=
```

### x moonshot --cfg maxtoken=

Maximale Token-Anzahl festlegen, nicht erforderlich


- **Verwendung**:

```sh
x moonshot --cfg|cfg maxtoken=
```

### x moonshot --cfg set

Moonshot-Konfiguration festlegen


- **Verwendung**:

```sh
x moonshot --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x moonshot --cfg set apikey=](#x-moonshot-cfg-set-apikey) | apikey |
| [x moonshot --cfg set model=](#x-moonshot-cfg-set-model) | Modellauswahl (Standard kimi-latest) |
| [x moonshot --cfg set maxtoken=](#x-moonshot-cfg-set-maxtoken) | Maximale Token-Anzahl festlegen, nicht erforderlich |


### x moonshot --cfg set apikey=

apikey


- **Verwendung**:

```sh
x moonshot --cfg|cfg set apikey=
```

### x moonshot --cfg set model=

Modellauswahl (Standard kimi-latest)


- **Verwendung**:

```sh
x moonshot --cfg|cfg set model=
```

### x moonshot --cfg set maxtoken=

Maximale Token-Anzahl festlegen, nicht erforderlich


- **Verwendung**:

```sh
x moonshot --cfg|cfg set maxtoken=
```

### x moonshot --cfg rm

Angegebenes Konfigurationselement entfernen


- **Verwendung**:

```sh
x moonshot --cfg|cfg rm
```