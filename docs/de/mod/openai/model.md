---
url: /de/mod/openai/model.md
---
# x openai model

Modellinformationen abrufen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x openai model ls](#x-openai-model-ls) | Alle Modelle auflisten |
| [x openai model ll](#x-openai-model-ll) | Detaillierte Modellinformationen abrufen |
| [x openai model set](#x-openai-model-set) | Standardmodell festlegen |
| [x openai model get](#x-openai-model-get) | Das derzeit aktive Modell abrufen |


### x openai model ls

Alle Modelle auflisten


- **Verwendung**:

```sh
x openai model ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ausgabeformat<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x openai model ll

Detaillierte Modellinformationen abrufen


- **Verwendung**:

```sh
x openai model ll
```

### x openai model set

Standardmodell festlegen


- **Verwendung**:

```sh
x openai model set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Festzulegendes Modell |


### x openai model get

Das derzeit aktive Modell abrufen


- **Verwendung**:

```sh
x openai model get
```