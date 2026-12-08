---
url: /pl/mod/cwe/info.md
---
# x cwe info

Wyszukaj jeden lub więcej rekordów CWE po id (pełny opis, powiązane słabości, środki zaradcze, konsekwencje itd.)

## Przykłady

Wyświetl pełny rekord CWE-79 (XSS) jako blok YAML

```sh
x cwe info CWE-79
```

Forma czystego id (prefiks `CWE-` jest opcjonalny)

```sh
x cwe info 79
```

Wyszukaj kilka identyfikatorów CWE w jednym wywołaniu

```sh
x cwe info CWE-79 CWE-89 CWE-1004
```

Wypiszuj po jednym wierszu JSON dla każdego id

```sh
x cwe info CWE-79 --json
```

Wypisuj tylko kanoniczne id (przydatne w potokach)

```sh
x cwe info CWE-79 --raw
```

## Użycie

```sh
x cwe info
```