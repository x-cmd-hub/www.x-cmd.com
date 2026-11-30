---
url: /de/mod/jina/embedding.md
---
# x jina embedding

Die Bedeutung von Text mit Vektoren darstellen

## Beispiele

Vektordaten für die Zeichenkette 'how are you' erzeugen

```sh
x jina embed generate how are you
```

Vektordaten für die Zeichenkette 'license file' erzeugen

```sh
x jina embed generate --file license
```

Vektordaten für die Zeichenkette "how are you" streamweise erzeugen

```sh
echo how are you | x jina embed generate -
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x jina embedding model](#x-jina-embedding-model) | Verwaltung des Embedding-Modells |
| [x jina embedding generate](#x-jina-embedding-generate) | Embedding-Daten erzeugen |


### x jina embedding model

Verwaltung des Embedding-Modells


- **Beispiele**:

Die verfügbaren Embedding-Modelle interaktiv auflisten

```sh
x jina embed model ls
```

Das Embedding-Modell auf jina-embeddings-v2-base-en setzen

```sh
x jina embed model set jina-embeddings-v2-base-en
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x jina embedding model ls](#x-jina-embedding-model-ls) | Alle verfügbaren Embedding-Modelle auflisten |
| [x jina embedding model set](#x-jina-embedding-model-set) | Embedding-Modell setzen |
| [x jina embedding model get](#x-jina-embedding-model-get) | Aktuelles Embedding-Modell abrufen |


### x jina embedding model ls

Alle verfügbaren Embedding-Modelle auflisten


- **Verwendung**:

```sh
x jina embedding|embed model ls
```

### x jina embedding model set

Embedding-Modell setzen


- **Verwendung**:

```sh
x jina embedding|embed model set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Modellname |


### x jina embedding model get

Aktuelles Embedding-Modell abrufen


- **Verwendung**:

```sh
x jina embedding|embed model get
```

### x jina embedding generate

Embedding-Daten erzeugen


- **Beispiele**:

Vektordaten für die Zeichenkette 'how are you' erzeugen

```sh
x jina embed generate how are you
```

Vektordaten für die Zeichenkette 'license file' erzeugen

```sh
x jina embed generate --file license
```

- **Verwendung**:

```sh
x jina embedding|embed generate [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-d`, `--data` |  | Text, der Embedding-Daten erzeugt |
| `-f`, `--file` |  | Den Inhalt der Datei als Text verwenden, der Embedding-Daten erzeugt |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yml` | Die Ergebnisse im YAML-Format ausgeben |
