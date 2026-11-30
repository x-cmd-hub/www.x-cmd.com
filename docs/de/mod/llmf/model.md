---
url: /de/mod/llmf/model.md
---
# x llmf model

Lokale Modellverwaltung mit Download, Import, Export und Abfrage

## Beispiele

Beispiel: lokal heruntergeladene Modelle auflisten

```sh
x llmf model ls
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x llmf model default](#x-llmf-model-default) | Einstellungen des Standardmodells verwalten |
| [x llmf model ls](#x-llmf-model-ls) | Lokal heruntergeladene Modelle auflisten |
| [x llmf model la](#x-llmf-model-la) | Alle herunterladbaren Modelle interaktiv durchsuchen (TUI-Oberfläche) |
| [x llmf model info](#x-llmf-model-info) | Detaillierte Modellinformationen anzeigen |
| [x llmf model which](#x-llmf-model-which) | Lokalen Speicherpfad des Modells abfragen |
| [x llmf model download](#x-llmf-model-download) | Angegebenes Modell aus dem Repository herunterladen |
| [x llmf model export](#x-llmf-model-export) | Lokales Modell in ein angegebenes Verzeichnis exportieren |
| [x llmf model import](#x-llmf-model-import) | Externe GGUF-Datei als lokales Modell importieren |
| [x llmf model remove](#x-llmf-model-remove) | Lokal heruntergeladenes Modell entfernen |


### x llmf model default

Einstellungen des Standardmodells verwalten


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x llmf model default get](#x-llmf-model-default-get) | Aktuelles Standardmodell anzeigen |
| [x llmf model default set](#x-llmf-model-default-set) | Standardmodell festlegen |


### x llmf model default get

Aktuelles Standardmodell anzeigen


- **Verwendung**:

```sh
x llmf model default get
```

### x llmf model default set

Standardmodell festlegen


- **Verwendung**:

```sh
x llmf model default set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |


### x llmf model ls

Lokal heruntergeladene Modelle auflisten


- **Verwendung**:

```sh
x llmf model ls
```

### x llmf model la

Alle herunterladbaren Modelle interaktiv durchsuchen (TUI-Oberfläche)


- **Verwendung**:

```sh
x llmf model la
```

### x llmf model info

Detaillierte Modellinformationen anzeigen


- **Verwendung**:

```sh
x llmf model info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |


### x llmf model which

Lokalen Speicherpfad des Modells abfragen


- **Verwendung**:

```sh
x llmf model which <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |


### x llmf model download

Angegebenes Modell aus dem Repository herunterladen


- **Verwendung**:

```sh
x llmf model download <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |


### x llmf model export

Lokales Modell in ein angegebenes Verzeichnis exportieren


- **Beispiele**:

Export the local llava/llama-3-8b-v1_1/int4.gguf model to the target directory

```sh
x llmf model export llava/llama-3-8b-v1_1/int4.gguf path/to/target_directory
```

- **Verwendung**:

```sh
x llmf model export <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |
| `#2` | Pfad des Zielverzeichnisses |


### x llmf model import

Externe GGUF-Datei als lokales Modell importieren


- **Beispiele**:

Die Quelldatei als lokales Modell llava/llama-3-8b-v1_1/int4.gguf importieren

```sh
x llmf model import path/to/source_file llava/llama-3-8b-v1_1/int4.gguf
```

- **Verwendung**:

```sh
x llmf model import <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Quelldatei |
| `#2` | Name des Zielmodells |


### x llmf model remove

Lokal heruntergeladenes Modell entfernen


- **Verwendung**:

```sh
x llmf model remove <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |
