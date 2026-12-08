---
url: /pl/mod/ascii.md
---
# x ascii

Moduł ascii został zaprojektowany do obsługi zadań związanych z ASCII, takich jak przeglądanie tablicy kodów ASCII oraz wyświetlanie znaków, obrazów i artystycznych fajerwerków w postaci sztuki ASCII.

Z wyjątkiem podpolecenia table zaimplementowanego w shell/awk, pozostałe polecenia używają pkg lub npm i są pobierane oraz uruchamiane na żądanie; na przykład cfont i map korzystają z modułów hostowanych na npm i są pobierane oraz uruchamiane na żądanie z minimalnymi uprawnieniami za pośrednictwem deno.

## Przykłady

Przykład: wyświetl tablicę kodów ASCII

```sh
x ascii table
```

Przykład: wyświetl kody ASCII dla małych liter

```sh
x ascii table lower
```

Przykład: wyświetl kod ASCII dla Ctrl-A

```sh
x ascii table ^A
```

Przykład: wyświetl znak dla szesnastkowej 0x41

```sh
x ascii table 0x41
```

Przykład: zamień 'x-cmd' na sztukę ASCII

```sh
x ascii cfont x-cmd
```

Przykład: utwórz sztukę ASCII z gradientem czerwono-niebieskim

```sh
x ascii cfont x-cmd -g red,blue
```

Przykład: wyśrodkuj tekst na czerwonym tle

```sh
x ascii cfont x-cmd -a center -b red
```

Przykład: wyświetl animację sztucznych ogni ASCII demo 1

```sh
x ascii firework -d 1
```

Przykład: narysuj wykres liniowy ASCII dla 1-10

```sh
seq 1 10 | x ascii graph
```

Przykład: wyświetl ASCII mapę świata w terminalu

```sh
x ascii map
```

Przykład: zamień obraz na sztukę ASCII

```sh
x ascii imagec photo.jpg
```

Przykład: wyrenderuj diagram Mermaid w terminalu

```sh
x ascii mermaid
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ascii table](/pl/mod/ascii/table.md) | Przejrzyj tablicę kodów ASCII |
| [x ascii cfonts](/pl/mod/ascii/cfonts.md) | Zamień ciąg znaków na sztukę ASCII |
| [x ascii imagec](/pl/mod/ascii/imagec.md) | Zamień obraz na sztukę ASCII za pomocą ascii-image-converter |
| [x ascii map](/pl/mod/ascii/map.md) | Spójrz na mapę świata |
| [x ascii graph](/pl/mod/ascii/graph.md) | Narysuj wykres liniowy ASCII |
| [x ascii mermaid](/pl/mod/ascii/mermaid.md) | Renderuj wykresy Mermaid w terminalu |
| [x ascii firework](/pl/mod/ascii/firework.md) | Pobierz i uruchom firework-rs, aby zasymulować fajerwerki w stylu ASCII (naciśnij esc, aby wyjść z programu) |
