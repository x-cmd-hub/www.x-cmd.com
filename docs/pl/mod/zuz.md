---
url: /pl/mod/zuz.md
---
# x zuz

Ten moduł obsługuje wiele formatów rozpakowywania, takich jak tar, gz, xz, 7z, zst, zip, bz, Z i rar (tylko rozpakowywanie). W pierwszej kolejności korzysta z oprogramowania systemowego, ale jeśli jest niedostępne, automatycznie pobiera potrzebne oprogramowanie (7zip, zstd itd.).


::: tip Ponieważ kompresja i dekompresja są często używane, x-cmd udostępnia także dwa aliasy:
- `x zuz z`  -&gt; `x z`
- `x zuz uz` -&gt; `x uz`
:::


## Przykłady

Skompresuj wskazany plik lub folder do archiwum w określonym formacie.

```sh
x z <file name>.<Compression format> <file or folder>
```

Rozpakuj wskazane archiwum do wskazanego katalogu, domyślnie do bieżącego katalogu.

```sh
x uz <Compressed file name> <Target directory>
```

Rozpakuj wskazany plik i usuń plik źródłowy po rozpakowaniu.

```sh
x uzr <Compressed file name>
```

Wypisuje pliki zawarte w pliku test.tar.gz

```sh
x zuz ls <Compressed file name>
```
![zuz obraz memiczny](https://imgs.xkcd.com/comics/tar.png)

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x zuz z](/pl/mod/zuz/z.md) | Skompresuj plik |
| [x zuz uz](/pl/mod/zuz/uz.md) | Rozpakuj plik |
| [x zuz uzr](/pl/mod/zuz/uzr.md) | Rozpakuj plik, a następnie usuń plik źródłowy |
| [x zuz ls](/pl/mod/zuz/ls.md) | Wyświetl zawartość skompresowanego pliku |
| [x zuz show](/pl/mod/zuz/show.md) | Wyświetl formaty plików obsługiwane przez zuz |
