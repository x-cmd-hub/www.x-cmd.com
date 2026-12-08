---
url: /pl/mod/eget/extract.md
---
# x eget extract

Wyodrębnij plik binarny z lokalnego archiwum

## Przykłady

Wyodrębnij do bieżącego katalogu

```sh
x eget extract ./rg-14.1.0.tar.gz
```

Wyodrębnij do wskazanego katalogu

```sh
x eget extract --to /usr/local/bin ./rg-14.1.0.tar.gz
```

Wyodrębnij konkretny plik za pomocą wzorca nazwy

```sh
x eget extract -f 'rg*' ./archive.tar.gz
```

Wyodrębnij całą zawartość archiwum

```sh
x eget extract --all ./archive.tar.gz
```

## Użycie

```sh
x eget extract
```