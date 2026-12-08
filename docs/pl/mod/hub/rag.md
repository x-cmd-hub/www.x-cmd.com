---
url: /pl/mod/hub/rag.md
---
# x hub rag

Baza wiedzy RAG — przeszukiwanie, przesyłanie i zarządzanie osobistymi dokumentami wiedzy

## Przykłady

Szukaj odpowiedzi w bazie wiedzy (domyślnie mod + osobista baza wiedzy).

```sh
x hub rag ask <question>
```

Szukaj tylko w oficjalnej dokumentacji modułów x-cmd.

```sh
x hub rag ask <question> --scope mod
```

Prześlij plik i zindeksuj go do wyszukiwania AI (zużywa tokeny).

```sh
x hub rag upload <file>
```

Wypisz przesłane pliki bazy wiedzy.

```sh
x hub rag list
```

Pokaż zużycie tokenów RAG w tym miesiącu.

```sh
x hub rag quota
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hub rag ask](#x-hub-rag-ask) | Szukaj odpowiedzi w bazie wiedzy. Domyślnie przeszukuje mod i osobistą bazę wiedzy, zakres można określić przez --scope. |
| [x hub rag upload](#x-hub-rag-upload) | Prześlij plik i zindeksuj go do wyszukiwania AI. Zużywa tokeny proporcjonalnie do rozmiaru pliku (~1 bajt = 1 token). Wyszukiwalny dopiero po następnym cyklu synchronizacji AutoRAG (do 1 godziny). Przesyłanie jest w całości odrzucane, gdy kwota tokenów jest niewystarczająca. |
| [x hub rag list](#x-hub-rag-list) | Wypisz przesłane pliki osobistej bazy wiedzy (lista płaska). |
| [x hub rag delete](#x-hub-rag-delete) | Usuń plik lub katalog z bazy wiedzy (katalogi są usuwane rekurencyjnie). Tokeny już zużyte na indeksowanie nie są zwracane. |
| [x hub rag quota](#x-hub-rag-quota) | Pokaż zużycie tokenów RAG w tym miesiącu, pozostałą kwotę i czas resetowania. |


### x hub rag ask

Szukaj odpowiedzi w bazie wiedzy. Domyślnie przeszukuje mod i osobistą bazę wiedzy, zakres można określić przez --scope.


- **Użycie**:

```sh
x hub rag ask <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Pytanie do wyszukania. |


### x hub rag upload

Prześlij plik i zindeksuj go do wyszukiwania AI. Zużywa tokeny proporcjonalnie do rozmiaru pliku (~1 bajt = 1 token). Wyszukiwalny dopiero po następnym cyklu synchronizacji AutoRAG (do 1 godziny). Przesyłanie jest w całości odrzucane, gdy kwota tokenów jest niewystarczająca.


- **Użycie**:

```sh
x hub rag upload|put <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka przesyłanego pliku. |


### x hub rag list

Wypisz przesłane pliki osobistej bazy wiedzy (lista płaska).


- **Użycie**:

```sh
x hub rag list|ls
```

### x hub rag delete

Usuń plik lub katalog z bazy wiedzy (katalogi są usuwane rekurencyjnie). Tokeny już zużyte na indeksowanie nie są zwracane.


- **Użycie**:

```sh
x hub rag delete|rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa pliku lub ścieżka katalogu do usunięcia. |


### x hub rag quota

Pokaż zużycie tokenów RAG w tym miesiącu, pozostałą kwotę i czas resetowania.


- **Użycie**:

```sh
x hub rag quota
```