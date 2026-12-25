---
url: /pt-pt/mod/ffmpeg.md
---
# x ffmpeg

Este módulo dá prioridade à utilização do comando ffmpeg presente no ambiente

Se o ambiente atual não tiver o comando ffmpeg, o módulo usará o módulo pixi para o instalar rapidamente e chamar o ffmpeg de forma a não afetar o ambiente atual.

## Exemplos

Converter vídeo do formato mp4 para o formato avi

```sh
x ffmpeg -i test.mp4 test.avi
```

Extrair o som de um vídeo e guardá-lo como MP3

```sh
x ffmpeg -i test.mp4 -vn test.mp3
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ffmpeg --](/pt-pt/mod/ffmpeg/--.md) | Executar o comando 'ffmpeg' diretamente |
