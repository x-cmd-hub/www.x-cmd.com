---
url: /mod/whisper/dictate.md
---
# x whisper dictate

Speech to Text

## Usage

```sh
x whisper dictate [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;file dir&gt; |  | The file path of the audio file to be recognized |
| `-m`, `--model` &lt;name&gt; |  | Explicitly specify the model for recognition |
| `-o`, `-of`, `--output-file` &lt;name&gt; |  | Output result in a file |
| `-t`, `--threads` &lt;N&gt; |  | number of threads to use during computation |
| `-p`, `--processors` &lt;N&gt; |  | number of processors to use during computation |
| `-ot`, `--offset-t` &lt;N&gt; |  | Time offset in milliseconds |
| `-on`, `--offset-n` &lt;N&gt; |  | Segment index offset |
| `-d`, `--duration` &lt;N&gt; |  | Duration of audio to process in milliseconds |
| `-mc`, `--max-context` &lt;N&gt; |  | Maximum number of text context tokens to store |
| `-ml`, `--max-len` &lt;N&gt; |  | Maximum segment length in characters |
| `-bo`, `--best-of` &lt;N&gt; |  | Number of best candidates to keep |
| `-bs`, `--beam-size` &lt;N&gt; |  | Beam size for beam search |
| `-wt`, `--word-thold` &lt;N&gt; |  | Word timestamp probability threshold |
| `-et`, `--entropy-thold` &lt;N&gt; |  | Entropy threshold for decoder fail |
| `-lpt`, `--logprob-thold` &lt;N&gt; |  | Log probability threshold for decoder fail |
| `-l`, `--language` &lt;LANG&gt; |  | Spoken language |
| `--prompt` &lt;PROMPT&gt; |  | Initial prompt |
| `-oved`, `--ov-e-device` &lt;DNAME&gt; |  | The OpenVINO device used for encode inference |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | output result in a CSV file |
| `--json` | output result in a JSON file |
| `--txt` | Output result in a text file |
| `--srt` | Output result in a srt(subtitles) file |
| `--karaok` | output script for generating karaoke video |
| `-fp`, `--font-path` | Path to a monospace font for karaoke video |
| `-ovtt`, `--output-vtt` | Output result in a vtt file |
| `-sow`, `--split-on-word` | Split on word rather than on token |
| `-debug`, `--debug-mode` | Enable debug mode |
| `-tr`, `--translate` | Translate from source language to English |
| `-di`, `--diarize` | Stereo audio diarization |
| `-tdrz`, `--tinydiarize` | Enable tinydiarize (requires a tdrz model) |
| `-nf`, `--no-fallback` | Do not use temperature fallback while decoding |
| `-ojf`, `--output-json-full` | Include more information in the JSON file |
| `-ps`, `--print-special` | Print special tokens |
| `-pc`, `--print-colors` | Print colors |
| `-pp`, `--print-progress` | Print progress |
| `-nt`, `--no-timestamps` | Do not print timestamps |
| `-dl`, `--detect-language` | Exit after automatically detecting language |
| `-ls`, `--log-score` | Log best decoder scores of tokens |
| `-ng`, `--no-gpu` | Disable GPU |
