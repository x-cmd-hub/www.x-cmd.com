---
url: /de/mod/kimi/--cfg.md
---
# x kimi --cfg

Konfigurationsverwaltung, z. B. apikey und Standard-Proxy für Anfragen

## Beispiele

Aktuelle Konfiguration des kimi-Moduls ausgeben.

```sh
x kimi --cfg cat
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x kimi --cfg cat](#x-kimi-cfg-cat) | Konfigurationselemente ausgeben |
| [x kimi --cfg apikey=](#x-kimi-cfg-apikey) | apikey |
| [x kimi --cfg model=](#x-kimi-cfg-model) | Modellauswahl (Standard kimi-for-code) |
| [x kimi --cfg maxtoken=](#x-kimi-cfg-maxtoken) | Maximale Tokenanzahl festlegen, nicht erforderlich |
| [x kimi --cfg set](#x-kimi-cfg-set) | kimi-code-Konfiguration einrichten |


### x kimi --cfg cat

Konfigurationselemente ausgeben


- **Verwendung**:

```sh
x kimi --cfg|cfg cat
```

### x kimi --cfg apikey=

apikey


- **Verwendung**:

```sh
x kimi --cfg|cfg apikey=
```

### x kimi --cfg model=

Modellauswahl (Standard kimi-for-code)


- **Verwendung**:

```sh
x kimi --cfg|cfg model=
```

### x kimi --cfg maxtoken=

Maximale Tokenanzahl festlegen, nicht erforderlich


- **Verwendung**:

```sh
x kimi --cfg|cfg maxtoken=
```

### x kimi --cfg set

kimi-code-Konfiguration einrichten


- **Verwendung**:

```sh
x kimi --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x kimi --cfg set apikey=](#x-kimi-cfg-set-apikey) | apikey |
| [x kimi --cfg set model=](#x-kimi-cfg-set-model) | Modellauswahl (Standard kimi-for-code) |
| [x kimi --cfg set maxtoken=](#x-kimi-cfg-set-maxtoken) | Maximale Tokenanzahl festlegen, nicht erforderlich |


### x kimi --cfg set apikey=

apikey


- **Verwendung**:

```sh
x kimi --cfg|cfg set apikey=
```

### x kimi --cfg set model=

Modellauswahl (Standard kimi-for-code)


- **Verwendung**:

```sh
x kimi --cfg|cfg set model=
```

### x kimi --cfg set maxtoken=

Maximale Tokenanzahl festlegen, nicht erforderlich


- **Verwendung**:

```sh
x kimi --cfg|cfg set maxtoken=
```