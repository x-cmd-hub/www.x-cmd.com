---
url: /pl/mod/cwe.md
---
# x cwe

Interfejs wiersza poleceń CWE, napędzany przez x-cmd, pobiera katalog MITRE CWE za pomocą curl.


::: tip
- Nie jest wymagany klucz API. Dane pochodzą bezpośrednio z publicznego katalogu MITRE CWE.
- Pierwsze wywołanie pobiera `2000.csv.zip` (~640 KB) i zapisuje go lokalnie w pamięci podręcznej.
- Katalog w pamięci podręcznej rzadko się zmienia (30-dniowy TTL); wymuś odświeżenie poleceniem `x cwe update`.
- Katalog jest duży (969+ wpisów) — użyj `x cwe fz` do interaktywnego przeglądania lub `x cwe ls --tsv | grep <pattern>` w skryptach.
- Pełny wpis (opis, powiązane słabości, środki zaradcze, konsekwencje, zaobserwowane przykłady) uzyskasz poleceniem `x cwe info CWE-NNN`.
:::


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cwe info](/pl/mod/cwe/info.md) | Wyszukaj jeden lub więcej rekordów CWE po id (pełny opis, powiązane słabości, środki zaradcze, konsekwencje itd.) |
| [x cwe ls](/pl/mod/cwe/ls.md) | Strumieniuje wszystkie zbuforowane wiersze CWE. TTY → selektor fzf; potok → TSV. Automatycznie odświeża się, gdy pamięć podręczna jest nieaktualna (&gt;30 dni). |
| [x cwe fz](/pl/mod/cwe/fz.md) | Interaktywny selektor fzf dla wszystkich CWE w pamięci podręcznej |
| [x cwe update](/pl/mod/cwe/update.md) | Odśwież lokalną pamięć podręczną CWE z MITRE |
| [x cwe data](/pl/mod/cwe/data.md) | Zarządzaj lokalną pamięcią podręczną CWE; sprawdź jej lokalizację, stan i bazowy adres URL |
| [x cwe --](/pl/mod/cwe/--.md) | skrót `x cwe info` — traktuj goły argument jako id CWE |
