---
url: /pt-pt/mod/whisper/dictate.md
---
# x whisper dictate

Fala para texto

## Utilização

```sh
x whisper dictate [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;file dir&gt; |  | O caminho do ficheiro de áudio a reconhecer |
| `-m`, `--model` &lt;name&gt; |  | Especificar explicitamente o modelo para o reconhecimento |
| `-o`, `-of`, `--output-file` &lt;name&gt; |  | Gravar o resultado num ficheiro |
| `-t`, `--threads` &lt;N&gt; |  | Número de threads a usar durante o cálculo |
| `-p`, `--processors` &lt;N&gt; |  | Número de processadores a usar durante o cálculo |
| `-ot`, `--offset-t` &lt;N&gt; |  | Deslocamento de tempo em milissegundos |
| `-on`, `--offset-n` &lt;N&gt; |  | Deslocamento do índice de segmento |
| `-d`, `--duration` &lt;N&gt; |  | Duração do áudio a processar em milissegundos |
| `-mc`, `--max-context` &lt;N&gt; |  | Número máximo de tokens de contexto de texto a armazenar |
| `-ml`, `--max-len` &lt;N&gt; |  | Comprimento máximo do segmento em caracteres |
| `-bo`, `--best-of` &lt;N&gt; |  | Número dos melhores candidatos a manter |
| `-bs`, `--beam-size` &lt;N&gt; |  | Tamanho do feixe para a pesquisa em feixe |
| `-wt`, `--word-thold` &lt;N&gt; |  | Limiar de probabilidade das marcas temporais das palavras |
| `-et`, `--entropy-thold` &lt;N&gt; |  | Limiar de entropia para falha do descodificador |
| `-lpt`, `--logprob-thold` &lt;N&gt; |  | Limiar de log-probabilidade para falha do descodificador |
| `-l`, `--language` &lt;LANG&gt; |  | Idioma falado |
| `--prompt` &lt;PROMPT&gt; |  | Prompt inicial |
| `-oved`, `--ov-e-device` &lt;DNAME&gt; |  | Dispositivo OpenVINO usado para a inferência de codificação |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--csv` | Gravar o resultado num ficheiro CSV |
| `--json` | Gravar o resultado num ficheiro JSON |
| `--txt` | Gravar o resultado num ficheiro de texto |
| `--srt` | Gravar o resultado num ficheiro srt (legendas) |
| `--karaok` | Gerar o script para criar o vídeo de karaokê |
| `-fp`, `--font-path` | Caminho para um tipo de letra monoespaçado para o vídeo de karaoke |
| `-ovtt`, `--output-vtt` | Gravar o resultado num ficheiro vtt |
| `-sow`, `--split-on-word` | Dividir por palavras em vez de tokens |
| `-debug`, `--debug-mode` | Ativar o modo de depuração |
| `-tr`, `--translate` | Traduzir do idioma de origem para o inglês |
| `-di`, `--diarize` | Diarização de falantes para áudio estéreo |
| `-tdrz`, `--tinydiarize` | Ativar tinydiarize (requer um modelo tdrz) |
| `-nf`, `--no-fallback` | Não usar o fallback de temperatura ao descodificar |
| `-ojf`, `--output-json-full` | Incluir mais informações no ficheiro JSON |
| `-ps`, `--print-special` | Imprimir os tokens especiais |
| `-pc`, `--print-colors` | Imprimir cores |
| `-pp`, `--print-progress` | Mostrar o progresso |
| `-nt`, `--no-timestamps` | Não imprimir marcas temporais |
| `-dl`, `--detect-language` | Sair após detetar o idioma automaticamente |
| `-ls`, `--log-score` | Registar as melhores pontuações do descodificador dos tokens |
| `-ng`, `--no-gpu` | Desativar a GPU |
