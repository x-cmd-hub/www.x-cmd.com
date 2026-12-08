---
url: /pl/mod/theme/cookbook-2.md
---

<Terminal demo="/cookbook/mod/theme.2.en.json" size="large" />

# x theme (2) - wzbogacaj doświadczenie w terminalu

## Dodawanie emoji do wiersza poleceń

Moduł `x theme` pozwala użytkownikom dodawać różne `emojis` do wiersza poleceń, dzięki czemu twój terminal staje się bardziej spersonalizowany i zabawny.

Na przykład dodaj emoji z kciukiem w górę (👍) do wiersza poleceń bieżącej sesji albo wyświetl pogodę w Zhongshan na dziś:

```sh
x theme feature try emoji 👍
x theme feature try emoji "$( curl -s "wttr.in/中山?format=%c" )"
```

![x theme feature - emoji](/pl/image/mod/theme.2_1.webp)

Jeśli chcesz dodać wybrane `emojis` do wiersza poleceń w środowisku globalnym, możesz użyć polecenia podobnego do poniższego:

```sh
x theme feature use emoji 👍
```

## Zmiana symboli w wierszu poleceń

Moduł `x theme` udostępnia funkcję modyfikowania symboli w wierszu poleceń. Jeśli interesują cię pewne kultury lub symbole i chcesz wyświetlać w wierszu konkretne symbole kulturowe, wypróbuj poniższe polecenia.

Na przykład spróbuj zmienić symbol wiersza poleceń w bieżącej sesji na znaki kultury taoistycznej albo kultury egipskiej:

```sh
x theme feature try symbol --topic dao
x theme feature try symbol --topic egypt
```

![x theme feature - symbol](/pl/image/mod/theme.2_2.webp)

## Użycie funkcji transient

Aby użytkownicy mogli bardziej skupić się na bieżącej operacji podczas pracy w terminalu i nie rozpraszać się zbędnymi informacjami, moduł `x theme` udostępnia też potężną funkcję — `transient`.

Po włączeniu funkcji transient stara zawartość wiersza poleceń będzie automatycznie czyszczona przy każdym wykonaniu polecenia, co ogranicza wyświetlanie nieistotnych informacji.

```sh
x theme feature try transient_enable always
```

![x theme feature - transient](/pl/image/mod/theme.2_3.webp)

---
[Więcej] Jeśli chcesz dowiedzieć się więcej o module theme, odwiedź oficjalną stronę x-cmd - x-cmd.com/mod/theme
