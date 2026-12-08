---
url: /pl/mod/ffmpeg.md
---
# x ffmpeg

Ten moduł preferuje użycie polecenia ffmpeg dostępnego w środowisku

Jeśli w bieżącym środowisku nie ma polecenia ffmpeg, moduł użyje modułu pixi, aby szybko zainstalować i wywołać ffmpeg w sposób nienaruszający bieżącego środowiska.

## Przykłady

Konwertuj wideo z formatu mp4 do formatu avi

```sh
x ffmpeg -i test.mp4 test.avi
```

Wyodrębnij dźwięk z filmu i zapisz go jako MP3

```sh
x ffmpeg -i test.mp4 -vn test.mp3
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ffmpeg --](/pl/mod/ffmpeg/--.md) | Bezpośrednie uruchomienie polecenia 'ffmpeg' |
