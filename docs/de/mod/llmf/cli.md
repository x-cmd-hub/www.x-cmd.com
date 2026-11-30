---
url: /de/mod/llmf/cli.md
---
# x llmf cli

Kommandozeilenmodus für schnelle einmalige Texterzeugung

## Beispiele

Beispiel: schnelle Texterzeugung über die Kommandozeile

```sh
x llmf cli -p 'Write a story about llamafile'
```

## Verwendung

```sh
x llmf cli [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Pfad der Modelldatei angeben (GGUF-Format) |
| `--mmproj` &lt;FPATH&gt; |  | Pfad des multimodalen Projektionsmodells angeben (LLaVA-Visionmodell) |
| `-p`, `--prompt` &lt;STRING&gt; |  | Prompt für die Texterzeugung festlegen |
| `-t`, `--temp` &lt;N&gt; |  | Generierungstemperatur festlegen (Zufallsgrad) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--stdin` | Inhalt von stdin lesen und an den Prompt anhängen |
| `-`, `--edit` | Interaktiven Editor zum Bearbeiten des Prompts verwenden |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x llmf cli --](#x-llmf-cli) | Native llamafile-CLI-Argumente übergeben |


### x llmf cli --

Native llamafile-CLI-Argumente übergeben


- **Verwendung**:

```sh
x llmf cli -- <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Zusätzliche Argumente für llamafile --cli |
