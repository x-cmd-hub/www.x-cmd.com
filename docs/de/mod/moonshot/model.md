---
url: /de/mod/moonshot/model.md
---
# x moonshot model

Modelle ansehen und verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x moonshot model ls](#x-moonshot-model-ls) | Alle Modelle auflisten |
| [x moonshot model set](#x-moonshot-model-set) | Modell festlegen |
| [x moonshot model get](#x-moonshot-model-get) | Aktuelles Modell abrufen |


### x moonshot model ls

Alle Modelle auflisten


- **Verwendung**:

```sh
x moonshot model ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ausgabeformat<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x moonshot model set

Modell festlegen


- **Verwendung**:

```sh
x moonshot model set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modell<br>`kimi-latest` &#124; `moonshot-v1-8k` &#124; `moonshot-v1-32k` &#124; `moonshot-v1-128k` |


### x moonshot model get

Aktuelles Modell abrufen


- **Verwendung**:

```sh
x moonshot model get
```