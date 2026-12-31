---
url: /pt-br/mod/ffmpeg.md
---
# x ffmpeg

Este módulo prioriza o uso do comando ffmpeg presente no ambiente

Se o ambiente atual não tiver o comando ffmpeg, o módulo usará o módulo pixi para instalá-lo rapidamente e chamar o ffmpeg de forma a não afetar o ambiente atual.

## Exemplo

Converter vídeo do formato mp4 para o formato avi

```sh
x ffmpeg -i test.mp4 test.avi
```

Extrair o som de um vídeo e salvá-lo como MP3

```sh
x ffmpeg -i test.mp4 -vn test.mp3
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ffmpeg --](/pt-br/mod/ffmpeg/--.md) | Executar o comando 'ffmpeg' diretamente |
