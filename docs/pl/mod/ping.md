---
url: /pl/mod/ping.md
---
# x ping

Narzędzie do testowania łączności sieciowej ping, sprawdzające, czy host jest osiągalny.

Obsługuje różne tryby wizualizacji, takie jak mapa ciepła, wykres słupkowy itp.

## Przykłady

Przykład: domyślnie wykonaj ping do bing.com

```sh
x ping
```

Przykład: ping do bing.com

```sh
x ping bing.com
```

Przykład: wyślij 4 pakiety ping do 8.8.8.8

```sh
x ping -c 4 8.8.8.8
```

Przykład: pokaż wyniki ping jako mapę ciepła

```sh
x ping --heatmap 8.8.8.8
```

Przykład: pokaż wyniki ping jako wykres słupkowy

```sh
x ping --bar bing.com
```

Przykład: przetwórz wyjście ping i pokaż jako mapę ciepła

```sh
ping bing.com | x ping vis --heatmap
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ping --run](/pl/mod/ping/--run.md) | Uruchom polecenie ping i wyświetl wyniki graficznie |
| [x ping vis](/pl/mod/ping/vis.md) | Wizualizuj wyniki wprowadzonego polecenia ping |
| [x ping --](/pl/mod/ping/--.md) | Uruchom bezpośrednio polecenie ping |
