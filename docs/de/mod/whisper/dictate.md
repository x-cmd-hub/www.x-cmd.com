---
url: /de/mod/whisper/dictate.md
---
# x whisper dictate

Sprache in Text

## Verwendung

```sh
x whisper dictate [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;file dir&gt; |  | Der Pfad der zu erkennenden Audiodatei |
| `-m`, `--model` &lt;name&gt; |  | Modell für die Erkennung explizit angeben |
| `-o`, `-of`, `--output-file` &lt;name&gt; |  | Ergebnis in eine Datei ausgeben |
| `-t`, `--threads` &lt;N&gt; |  | Anzahl der_threads für die Berechnung |
| `-p`, `--processors` &lt;N&gt; |  | Anzahl der Prozessoren für die Berechnung |
| `-ot`, `--offset-t` &lt;N&gt; |  | Zeitversatz in Millisekunden |
| `-on`, `--offset-n` &lt;N&gt; |  | Indexversatz des Segments |
| `-d`, `--duration` &lt;N&gt; |  | Dauer des zu verarbeitenden Audios in Millisekunden |
| `-mc`, `--max-context` &lt;N&gt; |  | Maximale Anzahl zu speichernder Textkontext-Tokens |
| `-ml`, `--max-len` &lt;N&gt; |  | Maximale Segmentlänge in Zeichen |
| `-bo`, `--best-of` &lt;N&gt; |  | Anzahl der beizubehaltenden besten Kandidaten |
| `-bs`, `--beam-size` &lt;N&gt; |  | Beam-Größe für die Beam-Suche |
| `-wt`, `--word-thold` &lt;N&gt; |  | Wahrscheinlichkeitsschwelle für Wortzeitstempel |
| `-et`, `--entropy-thold` &lt;N&gt; |  | Entropieschwelle für Dekoderfehler |
| `-lpt`, `--logprob-thold` &lt;N&gt; |  | Wahrscheinlichkeitsschwelle (Log) für Dekoderfehler |
| `-l`, `--language` &lt;LANG&gt; |  | Gesprochene Sprache |
| `--prompt` &lt;PROMPT&gt; |  | Anfangsprompt |
| `-oved`, `--ov-e-device` &lt;DNAME&gt; |  | Das für die Encode-Inferenz verwendete OpenVINO-Gerät |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--csv` | Ergebnis in einer CSV-Datei ausgeben |
| `--json` | Ergebnis in einer JSON-Datei ausgeben |
| `--txt` | Ergebnis in einer Textdatei ausgeben |
| `--srt` | Ergebnis in einer srt-Datei (Untertitel) ausgeben |
| `--karaok` | Skript zum Erzeugen eines Karaoke-Videos ausgeben |
| `-fp`, `--font-path` | Pfad zu einer Monospace-Schrift für Karaoke-Videos |
| `-ovtt`, `--output-vtt` | Ergebnis in einer vtt-Datei ausgeben |
| `-sow`, `--split-on-word` | An Wörtern statt an Tokens splitten |
| `-debug`, `--debug-mode` | Debug-Modus aktivieren |
| `-tr`, `--translate` | Von der Ausgangssprache ins Englische übersetzen |
| `-di`, `--diarize` | Sprechertrennung für Stereo-Audio |
| `-tdrz`, `--tinydiarize` | tinydiarize aktivieren (benötigt ein tdrz-Modell) |
| `-nf`, `--no-fallback` | Beim Decodieren keinen Temperatur-Fallback verwenden |
| `-ojf`, `--output-json-full` | Mehr Informationen in der JSON-Datei enthalten |
| `-ps`, `--print-special` | Spezielle Tokens ausgeben |
| `-pc`, `--print-colors` | Farben ausgeben |
| `-pp`, `--print-progress` | Fortschritt ausgeben |
| `-nt`, `--no-timestamps` | Keine Zeitstempel ausgeben |
| `-dl`, `--detect-language` | Nach automatischer Spracherkennung beenden |
| `-ls`, `--log-score` | Beste Dekoder-Punktzahlen der Tokens protokollieren |
| `-ng`, `--no-gpu` | GPU deaktivieren |
