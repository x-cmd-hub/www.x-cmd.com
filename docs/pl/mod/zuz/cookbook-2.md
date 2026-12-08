---
url: /pl/mod/zuz/cookbook-2.md
---

# x zuz (2) - Łatwe rozpakowywanie różnych archiwów

## Rozpakowywanie archiwów do bieżącego katalogu

`x uz` to skrót od polecenia `x zuz decompress`, służącego do rozpakowywania archiwów do bieżącego lub wskazanego katalogu. To polecenie pozwala łatwo rozpakowywać pliki, nie martwiąc się o konkretny format ani narzędzie do rozpakowywania.

Na przykład, aby rozpakować archiwum `zip` i wyodrębnić jego zawartość do bieżącego katalogu:

```sh
x uz gh_2.67.0_windows_amd64.zip
```

<!-- [image] Wyjście polecenia x uz przy rozpakowywaniu do bieżącego katalogu -->
![x uz 1](/pl/image/mod/zuz.2_1.webp)

Niezależnie od formatu archiwum `x uz` automatycznie dobierze odpowiednią metodę rozpakowywania na podstawie rozszerzenia pliku.

## Rozpakowywanie archiwów do wskazanego katalogu

`x uz` obsługuje rozpakowywanie archiwów do wskazanego katalogu — wystarczy podać ścieżkę docelowego katalogu.

Na przykład, aby rozpakować archiwum `zip` i wyodrębnić jego zawartość do katalogu `./gh`:

```sh
x uz gh_2.67.0_windows_amd64.zip ./gh
```

<!-- [image] Wyjście polecenia x uz przy rozpakowywaniu do wskazanego katalogu -->
![x uz 2](/pl/image/mod/zuz.2_2.webp)

Jeśli katalog `./gh` nie istnieje, `x uz` utworzy go automatycznie, dzięki czemu pliki zostaną poprawnie wyodrębnione do wskazanego miejsca.

## Rozpakowywanie archiwów i usuwanie ich po rozpakowaniu

Czasem użytkownicy chcą automatycznie usunąć archiwum po rozpakowaniu, aby zaoszczędzić miejsce na dysku. Pomocne będzie polecenie `x uzr` (skrót od `x zuz uzr`).

Na przykład, aby rozpakować archiwum `zip` i automatycznie je usunąć po rozpakowaniu:

```sh
x uzr gh_2.67.0_windows_amd64.zip
```

<!-- [image] Wyjście polecenia x uzr -->
![x uzr](/pl/image/mod/zuz.2_3.webp)

Jest to szczególnie przydatne przy obsłudze dużej liczby archiwów tymczasowych lub zadań zautomatyzowanych, zwłaszcza w przypadku dużych plików i częstego rozpakowywania, ponieważ skutecznie oszczędza miejsce na dysku.

---
[Więcej] Więcej informacji o module zuz znajdziesz na stronie x-cmd — x-cmd.com/mod/zuz
