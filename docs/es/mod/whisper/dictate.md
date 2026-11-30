---
url: /es/mod/whisper/dictate.md
---
# x whisper dictate

Voz a texto

## Uso

```sh
x whisper dictate [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;file dir&gt; |  | La ruta del archivo de audio que se reconocerá |
| `-m`, `--model` &lt;name&gt; |  | Especificar explícitamente el modelo para el reconocimiento |
| `-o`, `-of`, `--output-file` &lt;name&gt; |  | Guardar el resultado en un archivo |
| `-t`, `--threads` &lt;N&gt; |  | Número de hilos que se usarán durante el cálculo |
| `-p`, `--processors` &lt;N&gt; |  | Número de procesadores que se usarán durante el cálculo |
| `-ot`, `--offset-t` &lt;N&gt; |  | Desplazamiento temporal en milisegundos |
| `-on`, `--offset-n` &lt;N&gt; |  | Desplazamiento del índice de segmento |
| `-d`, `--duration` &lt;N&gt; |  | Duración del audio a procesar en milisegundos |
| `-mc`, `--max-context` &lt;N&gt; |  | Número máximo de tokens de contexto de texto que se almacenarán |
| `-ml`, `--max-len` &lt;N&gt; |  | Longitud máxima del segmento en caracteres |
| `-bo`, `--best-of` &lt;N&gt; |  | Número de los mejores candidatos que se conservarán |
| `-bs`, `--beam-size` &lt;N&gt; |  | Tamaño del haz para la búsqueda por haz |
| `-wt`, `--word-thold` &lt;N&gt; |  | Umbral de probabilidad de las marcas de tiempo de las palabras |
| `-et`, `--entropy-thold` &lt;N&gt; |  | Umbral de entropía para el fallo del decodificador |
| `-lpt`, `--logprob-thold` &lt;N&gt; |  | Umbral de probabilidad logarítmica para el fallo del decodificador |
| `-l`, `--language` &lt;LANG&gt; |  | Idioma hablado |
| `--prompt` &lt;PROMPT&gt; |  | Prompt inicial |
| `-oved`, `--ov-e-device` &lt;DNAME&gt; |  | Dispositivo OpenVINO usado para la inferencia de codificación |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--csv` | Guardar el resultado en un archivo CSV |
| `--json` | Guardar el resultado en un archivo JSON |
| `--txt` | Guardar el resultado en un archivo de texto |
| `--srt` | Guardar el resultado en un archivo srt (subtítulos) |
| `--karaok` | Generar el script para crear el vídeo de karaoke |
| `-fp`, `--font-path` | Ruta a una fuente monoespaciada para el vídeo de karaoke |
| `-ovtt`, `--output-vtt` | Guardar el resultado en un archivo vtt |
| `-sow`, `--split-on-word` | Dividir por palabras en lugar de por tokens |
| `-debug`, `--debug-mode` | Activar el modo de depuración |
| `-tr`, `--translate` | Traducir del idioma de origen al inglés |
| `-di`, `--diarize` | Diarización de hablantes para audio estéreo |
| `-tdrz`, `--tinydiarize` | Activar tinydiarize (requiere un modelo tdrz) |
| `-nf`, `--no-fallback` | No usar el respaldo de temperatura al decodificar |
| `-ojf`, `--output-json-full` | Incluir más información en el archivo JSON |
| `-ps`, `--print-special` | Imprimir los tokens especiales |
| `-pc`, `--print-colors` | Imprimir en color |
| `-pp`, `--print-progress` | Mostrar el progreso |
| `-nt`, `--no-timestamps` | No imprimir marcas de tiempo |
| `-dl`, `--detect-language` | Salir tras detectar automáticamente el idioma |
| `-ls`, `--log-score` | Registrar las mejores puntuaciones del decodificador de los tokens |
| `-ng`, `--no-gpu` | Desactivar la GPU |
