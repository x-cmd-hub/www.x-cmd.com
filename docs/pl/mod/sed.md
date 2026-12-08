---
url: /pl/mod/sed.md
---
# x sed

sed (Stream Editor) to potężne narzędzie do przetwarzania tekstu, które obsługuje przetwarzanie dużej ilości tekstu w sposób strumieniowy. Nadaje się do operacji takich jak wyszukiwanie, zastępowanie, wstawianie i usuwanie zawartości plików.

Ten moduł głównie wykorzystuje fzf do interaktywnego podglądu zmian w treści tekstu, umożliwiając użytkownikom dynamiczne przeglądanie efektów zmian wyrażeń i wyświetlanie różnic kontekstowych w tekście.

W oknie podglądu fzf możesz użyć skrótu `ctrl-s`, aby wykorzystać diff i zobaczyć różnice kontekstowe w treści tekstu.

## Przykłady

Przykład: Interaktywnie zobacz efekty wyszukiwania i zastępowania tekstu wyrażeniami

```sh
x sed <test.txt
```

Przykład: Podglądaj zmiany w pliku test.txt za pomocą fzf

```sh
x sed --fzfapp test.txt
```

Przykład: Zamień 'world' na 'universe'

```sh
echo "hello world" | x sed 's/world/universe/'
```

Przykład: Globalnie zamień wszystkie 'foo' na 'bar' w pliku

```sh
x sed 's/foo/bar/g' file.txt
```

Przykład: Wypisz wiersze od 2 do 5 pliku

```sh
x sed -n '2,5p' file.txt
```

Przykład: Usuń wiersze zawierające pattern

```sh
x sed '/pattern/d' file.txt
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x sed --fzfapp](/pl/mod/sed/--fzfapp.md) | Użyj fzf, aby zapewnić interaktywną aplikację dla sed |
| [x sed --cmd](/pl/mod/sed/--cmd.md) | Bezpośrednio uruchom polecenie sed |
