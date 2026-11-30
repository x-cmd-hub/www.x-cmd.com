---
url: /de/mod/llmf/serve.md
---
# x llmf serve

API-Servermodus mit OpenAI-kompatibler HTTP-Schnittstelle starten

## Beispiele

Beispiel: API-Server starten

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

## Verwendung

```sh
x llmf serve [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Pfad der Modelldatei angeben (GGUF-Format) |
| `--mmproj` &lt;FPATH&gt; |  | Pfad des multimodalen Projektionsmodells angeben (LLaVA-Visionmodell, GGUF-Format) |
| `-p`, `--port` &lt;PORT&gt; |  | Port für den Server festlegen |
| `--host` &lt;IPADDR&gt; |  | Adresse für den Server festlegen |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--nobrowser` | Beim Start keinen Browser automatisch öffnen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x llmf serve --](#x-llmf-serve) | Native llamafile-Serverargumente übergeben |
| [x llmf serve getembedding](#x-llmf-serve-getembedding) | Texteinbettungen erzeugen, benötigt die Modellreihe bge |


### x llmf serve --

Native llamafile-Serverargumente übergeben


- **Verwendung**:

```sh
x llmf serve -- <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Zusätzliche Argumente für llamafile --server |


### x llmf serve getembedding

Texteinbettungen erzeugen, benötigt die Modellreihe bge


- **Verwendung**:

```sh
x llmf serve getembedding [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Textzeichenfolge, für die ein Embedding erzeugt werden soll |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;FPATH&gt; |  | Textinhalt aus Datei lesen |
