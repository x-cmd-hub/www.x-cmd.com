---
url: /pl/mod/llmf/cli.md
---
# x llmf cli

Tryb wiersza poleceń do szybkiego jednorazowego generowania tekstu

## Przykłady

Przykład: szybkie generowanie tekstu z wiersza poleceń

```sh
x llmf cli -p 'Write a story about llamafile'
```

## Użycie

```sh
x llmf cli [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Określ ścieżkę pliku modelu (format GGUF) |
| `--mmproj` &lt;FPATH&gt; |  | Określ ścieżkę modelu projekcji multimodalnej (model wizyjny LLaVA) |
| `-p`, `--prompt` &lt;STRING&gt; |  | Ustaw prompt do generowania tekstu |
| `-t`, `--temp` &lt;N&gt; |  | Ustaw temperaturę generowania (poziom losowości) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--stdin` | Odczytaj zawartość ze stdin i dopisz do promptu |
| `-`, `--edit` | Użyj interaktywnego edytora do edycji promptu |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x llmf cli --](#x-llmf-cli) | Przekaż natywne argumenty CLI llamafile |


### x llmf cli --

Przekaż natywne argumenty CLI llamafile


- **Użycie**:

```sh
x llmf cli -- <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | Dodatkowe argumenty dla llamafile --cli |
