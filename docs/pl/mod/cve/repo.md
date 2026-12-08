---
url: /pl/mod/cve/repo.md
---
# x cve repo

Zarządzaj pełną lokalną kopią CVEProject/cvelistV5 (przestarzałe)

## Przykłady

Sklonuj lub pobierz CVEProject/cvelistV5 do pamięci podręcznej

```sh
x cve repo update
```

Wejdź do lokalnego klonu cvelistV5 (tworzy go, jeśli brakuje)

```sh
x cve repo cd
```

Wypisz surowy JSON pojedynczego identyfikatora CVE z lokalnego klonu

```sh
x cve repo info CVE-2024-0001
```

Wypisz wszystkie ścieżki plików JSON CVE w lokalnym klonie

```sh
x cve repo all
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cve repo update](#x-cve-repo-update) | Sklonuj CVEProject/cvelistV5 do pamięci podręcznej, jeśli brakuje, w przeciwnym razie wykonaj pull |
| [x cve repo cd](#x-cve-repo-cd) | Upewnij się, że lokalny klon istnieje, a następnie do niego wejdź |
| [x cve repo info](#x-cve-repo-info) | Wypisz surowy JSON pojedynczego identyfikatora CVE z lokalnego klonu |
| [x cve repo all](#x-cve-repo-all) | Wypisz wszystkie ścieżki plików JSON CVE w lokalnym klonie |


### x cve repo update

Sklonuj CVEProject/cvelistV5 do pamięci podręcznej, jeśli brakuje, w przeciwnym razie wykonaj pull


- **Użycie**:

```sh
x cve repo update
```

### x cve repo cd

Upewnij się, że lokalny klon istnieje, a następnie do niego wejdź


- **Użycie**:

```sh
x cve repo cd
```

### x cve repo info

Wypisz surowy JSON pojedynczego identyfikatora CVE z lokalnego klonu


- **Użycie**:

```sh
x cve repo info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator CVE, np. CVE-2024-0001 |


### x cve repo all

Wypisz wszystkie ścieżki plików JSON CVE w lokalnym klonie


- **Użycie**:

```sh
x cve repo all
```