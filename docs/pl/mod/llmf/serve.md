---
url: /pl/mod/llmf/serve.md
---
# x llmf serve

Uruchom tryb serwera API z interfejsem HTTP zgodnym z OpenAI

## Przykłady

Przykład: uruchomienie serwera API

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

## Użycie

```sh
x llmf serve [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Określ ścieżkę pliku modelu (format GGUF) |
| `--mmproj` &lt;FPATH&gt; |  | Określ ścieżkę modelu projekcji multimodalnej (model wizyjny LLaVA, format GGUF) |
| `-p`, `--port` &lt;PORT&gt; |  | Ustaw port nasłuchu serwera |
| `--host` &lt;IPADDR&gt; |  | Ustaw adres nasłuchu serwera |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--nobrowser` | Nie otwieraj automatycznie przeglądarki przy starcie |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x llmf serve --](#x-llmf-serve) | Przekaż natywne argumenty serwera llamafile |
| [x llmf serve getembedding](#x-llmf-serve-getembedding) | Generuj osadzenia tekstu, wymaga serii modeli bge |


### x llmf serve --

Przekaż natywne argumenty serwera llamafile


- **Użycie**:

```sh
x llmf serve -- <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | Dodatkowe argumenty dla llamafile --server |


### x llmf serve getembedding

Generuj osadzenia tekstu, wymaga serii modeli bge


- **Użycie**:

```sh
x llmf serve getembedding [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ciąg tekstu, dla którego wygenerować osadzenie |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;FPATH&gt; |  | Odczytaj zawartość tekstową z pliku |
