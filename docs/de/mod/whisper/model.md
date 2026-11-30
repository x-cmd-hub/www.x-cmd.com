---
url: /de/mod/whisper/model.md
---
# x whisper model

Lokale Modelle verwalten

## Beispiele

Speicherort des Modells abfragen

```sh
x whisper model which <model name>
```

Das base-Modell in das Verzeichnis model/test exportieren

```sh
x whisper model export base model/test
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x whisper model ls](#x-whisper-model-ls) | Alle herunterladbaren Modelle auflisten |
| [x whisper model which](#x-whisper-model-which) | Speicherort des Modells abfragen |
| [x whisper model download](#x-whisper-model-download) | Angegebenes Modell herunterladen |
| [x whisper model export](#x-whisper-model-export) | Angegebenes Modell exportieren |
| [x whisper model import](#x-whisper-model-import) | Angegebenes Modell importieren |
| [x whisper model rm](#x-whisper-model-rm) | Angegebenes Modell entfernen |


### x whisper model ls

Alle herunterladbaren Modelle auflisten


- **Verwendung**:

```sh
x whisper model ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Im JSON-Format ausgeben |
| `--csv` | Im CSV-Format ausgeben |


### x whisper model which

Speicherort des Modells abfragen


- **Verwendung**:

```sh
x whisper model which <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |


### x whisper model download

Angegebenes Modell herunterladen


- **Verwendung**:

```sh
x whisper model download <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |


### x whisper model export

Angegebenes Modell exportieren


- **Verwendung**:

```sh
x whisper model export <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |
| `#2` | Dateipfad |


### x whisper model import

Angegebenes Modell importieren


- **Verwendung**:

```sh
x whisper model import <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Dateipfad |
| `#2` | Modellname |


### x whisper model rm

Angegebenes Modell entfernen


- **Verwendung**:

```sh
x whisper model rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |
