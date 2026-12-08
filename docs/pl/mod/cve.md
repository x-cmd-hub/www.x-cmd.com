---
url: /pl/mod/cve.md
---
# x cve

Interfejs wiersza poleceń CVE, napędzany przez x-cmd, pobiera indeksy CVE z x-cmd/cve za pomocą curl.


::: tip x cve                          # przeglądanie / fzf wszystkich CVE w pamięci podręcznej (najnowsze najpierw)
- **4 polecenia, których faktycznie będziesz używać:**
  ```sh
  x cve info CVE-2024-0001       # wyszukiwanie po id (lub `x cve 2024-0001`)
  x cve detail CVE-2024-0001     # pobranie PEŁNEGO rekordu źródłowego (dotknięte, CWE, referencje, ADP)
  x shodan cve CVE-2024-0001     # wzbogacenie przez Shodan: EPSS, KEV, exploity, komunikaty producentów
  ```

  Zobacz &lt;https://x-cmd.com/mod/cve&gt; i &lt;https://x-cmd.com/mod/shodan/cve&gt;.
- Bez klucza API, bez sudo, bez usług działających w tle. `x cve` to lekki moduł shell oparty na rocznych TSV-ach skompresowanych xz, publikowanych codziennie w `github.com/x-cmd/cve/releases/download/data/`.
- **`x shodan cve` jest wart dodatkowego przeskoku**, gdy musisz sprawdzić, czy coś jest exploitable, kogo dotyczy i jaka jest łatka — Shodan agreguje EPSS, listę KEV, opisy exploitów i komunikaty producentów, których sam rekord CVE nie zawiera.
- Od drugiego wywołania trafienie w pamięć podręczną — bieżący rok odświeża się co 1 dzień, starsze lata pozostają w pamięci przez 180 dni.
- Skróty: `x cve 2026` to `x cve year --tsv 2026`; `x cve 2026-9999` to `x cve info CVE-2026-9999`; `x cve 2026-05` to `x cve year 2026 | grep CVE-2026-05`.
- Aby uzyskać pełny rekord źródłowy (dotknięte produkty, CWE, referencje, oś czasu, ADP), użyj `x cve detail CVE-YYYY-NNNN`.
:::


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cve info](/pl/mod/cve/info.md) | Wyszukaj jeden lub więcej rekordów CVE po id (lekka pamięć podręczna roczników; tylko szybkie pola) |
| [x cve detail](/pl/mod/cve/detail.md) | Pobierz PEŁNY rekord źródłowy z CVEProject/cvelistV5 (dotknięte produkty, CWE, referencje, metryki, oś czasu, ADP) |
| [x cve year](/pl/mod/cve/year.md) | Przeglądaj CVE opublikowane w danym roku |
| [x cve recent](/pl/mod/cve/recent.md) | Pokaż najnowsze opublikowane CVE |
| [x cve ls](/pl/mod/cve/ls.md) | Strumuje wszystkie wiersze CVE z pamięci podręcznej. TTY → selektor fzf; potok → TSV. Automatycznie odświeża bieżący i poprzedni rok, jeśli są nieaktualne (&gt;1h). |
| [x cve fz](/pl/mod/cve/fz.md) | Interaktywny selektor fzf nad wszystkimi CVE w pamięci podręcznej |
| [x cve update](/pl/mod/cve/update.md) | Odśwież lokalną pamięć podręczną CVE (manifest + wszystkie pliki roczne) |
| [x cve data](/pl/mod/cve/data.md) | Zarządzaj lokalną pamięcią podręczną CVE; sprawdzaj jej lokalizację, stan i bazowy URL |
| [x cve repo](/pl/mod/cve/repo.md) | Zarządzaj pełną lokalną kopią CVEProject/cvelistV5 (przestarzałe) |
| [x cve --](/pl/mod/cve/--.md) | Skrót dla `x cve info` — traktuj goły argument jako id CVE |
