---
url: /de/mod/jina/reranker.md
---
# x jina reranker

Reranker-Daten erzeugen

## Beispiele

Alle Reranker-Modelle auflisten

```sh
x jina reranker model ls
```

Die LICENSE-Datei mit dem Trennzeichen '\n' aufteilen und die drei Sätze mit der höchsten Ähnlichkeit zur Vektordarstellung von 'how are you' finden

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Herausfinden, welche der Dateien a und b die höchste Ähnlichkeit zum Inhalt von 'how are you' aufweist

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x jina reranker model](#x-jina-reranker-model) | Verwaltung des Reranker-Modells |
| [x jina reranker generate](#x-jina-reranker-generate) | Reranker-Daten erzeugen |


### x jina reranker model

Verwaltung des Reranker-Modells


- **Beispiele**:

Die verfügbaren Embedding-Modelle interaktiv auflisten

```sh
x jina reranker model ls
```

Das Embedding-Modell auf jina-reranker-v1-base-en setzen

```sh
x jina reranker model set jina-reranker-v1-base-en
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x jina reranker model ls](#x-jina-reranker-model-ls) | Alle verfügbaren Reranker-Modelle auflisten |
| [x jina reranker model set](#x-jina-reranker-model-set) | Reranker-Modell setzen |
| [x jina reranker model get](#x-jina-reranker-model-get) | Aktuelles Reranker-Modell abrufen |


### x jina reranker model ls

Alle verfügbaren Reranker-Modelle auflisten


- **Verwendung**:

```sh
x jina reranker model ls
```

### x jina reranker model set

Reranker-Modell setzen


- **Verwendung**:

```sh
x jina reranker model set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |


### x jina reranker model get

Aktuelles Reranker-Modell abrufen


- **Verwendung**:

```sh
x jina reranker model get
```

### x jina reranker generate

Reranker-Daten erzeugen


- **Beispiele**:

Die LICENSE-Datei mit dem Trennzeichen '\n' aufteilen und die drei Sätze mit der höchsten Ähnlichkeit zur Vektordarstellung von 'how are you' finden

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Herausfinden, welche der Dateien a und b die höchste Ähnlichkeit zum Inhalt von 'how are you' aufweist

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

- **Verwendung**:

```sh
x jina reranker generate [FLAGS] [SUB_COMMAND]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-t`, `--top` | Anzahl der anzuzeigenden Einträge |
| `--yml` | Die Ergebnisse im YAML-Format ausgeben |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x jina reranker generate -q](#x-jina-reranker-generate-q) | Abzufragende Daten |
| [x jina reranker generate -s](#x-jina-reranker-generate-s) | Trennzeichen |
| [x jina reranker generate -f](#x-jina-reranker-generate-f) | Abzurufende Dateien |


### x jina reranker generate -q

Abzufragende Daten


- **Verwendung**:

```sh
x jina reranker generate -q|--query
```

### x jina reranker generate -s

Trennzeichen


- **Verwendung**:

```sh
x jina reranker generate -s|--sep
```

### x jina reranker generate -f

Abzurufende Dateien


- **Verwendung**:

```sh
x jina reranker generate -f|--file <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Dateipfad |
