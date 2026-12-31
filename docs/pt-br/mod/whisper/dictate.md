---
url: /pt-br/mod/whisper/dictate.md
---
# x whisper dictate

Fala para texto

## Uso

```sh
x whisper dictate [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;file dir&gt; |  | O caminho do arquivo de áudio a ser reconhecido |
| `-m`, `--model` &lt;name&gt; |  | Especificar explicitamente o modelo para o reconhecimento |
| `-o`, `-of`, `--output-file` &lt;name&gt; |  | Gravar o resultado em um arquivo |
| `-t`, `--threads` &lt;N&gt; |  | Número de threads a serem usados durante o cálculo |
| `-p`, `--processors` &lt;N&gt; |  | Número de processadores a serem usados durante o cálculo |
| `-ot`, `--offset-t` &lt;N&gt; |  | Deslocamento de tempo em milissegundos |
| `-on`, `--offset-n` &lt;N&gt; |  | Deslocamento do índice de segmento |
| `-d`, `--duration` &lt;N&gt; |  | Duração do áudio a processar em milissegundos |
| `-mc`, `--max-context` &lt;N&gt; |  | Número máximo de tokens de contexto de texto a armazenar |
| `-ml`, `--max-len` &lt;N&gt; |  | Comprimento máximo do segmento em caracteres |
| `-bo`, `--best-of` &lt;N&gt; |  | Número dos melhores candidatos a manter |
| `-bs`, `--beam-size` &lt;N&gt; |  | Tamanho do feixe para a busca em feixe |
| `-wt`, `--word-thold` &lt;N&gt; |  | Limiar de probabilidade dos carimbos de tempo das palavras |
| `-et`, `--entropy-thold` &lt;N&gt; |  | Limiar de entropia para falha do decodificador |
| `-lpt`, `--logprob-thold` &lt;N&gt; |  | Limiar de log-probabilidade para falha do decodificador |
| `-l`, `--language` &lt;LANG&gt; |  | Idioma falado |
| `--prompt` &lt;PROMPT&gt; |  | Prompt inicial |
| `-oved`, `--ov-e-device` &lt;DNAME&gt; |  | Dispositivo OpenVINO usado para a inferência de codificação |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--csv` | Gravar o resultado em um arquivo CSV |
| `--json` | Gravar o resultado em um arquivo JSON |
| `--txt` | Gravar o resultado em um arquivo de texto |
| `--srt` | Gravar o resultado em um arquivo srt (legendas) |
| `--karaok` | Gerar o script para criar o vídeo de karaokê |
| `-fp`, `--font-path` | Caminho para uma fonte monoespaçada para o vídeo de karaokê |
| `-ovtt`, `--output-vtt` | Gravar o resultado em um arquivo vtt |
| `-sow`, `--split-on-word` | Dividir por palavras em vez de tokens |
| `-debug`, `--debug-mode` | Ativar o modo de depuração |
| `-tr`, `--translate` | Traduzir do idioma de origem para o inglês |
| `-di`, `--diarize` | Diarização de falantes para áudio estéreo |
| `-tdrz`, `--tinydiarize` | Ativar tinydiarize (requer um modelo tdrz) |
| `-nf`, `--no-fallback` | Não usar o fallback de temperatura ao decodificar |
| `-ojf`, `--output-json-full` | Incluir mais informações no arquivo JSON |
| `-ps`, `--print-special` | Imprimir os tokens especiais |
| `-pc`, `--print-colors` | Imprimir cores |
| `-pp`, `--print-progress` | Exibir o progresso |
| `-nt`, `--no-timestamps` | Não imprimir carimbos de tempo |
| `-dl`, `--detect-language` | Sair após detectar o idioma automaticamente |
| `-ls`, `--log-score` | Registrar as melhores pontuações do decodificador dos tokens |
| `-ng`, `--no-gpu` | Desativar a GPU |
