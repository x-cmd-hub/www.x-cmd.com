---
url: /pl/mod/jina/reranker.md
---
# x jina reranker

Wygeneruj dane rerankera

## Przykłady

Wypisz wszystkie modele rerankera

```sh
x jina reranker model ls
```

Podziel plik LICENSE separatorem '\n' i znajdź trzy zdania najbardziej podobne do reprezentacji wektorowej 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Sprawdzić, który z plików a i b jest najbardziej podobny do treści 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x jina reranker model](#x-jina-reranker-model) | Zarządzanie modelem rerankera |
| [x jina reranker generate](#x-jina-reranker-generate) | Wygeneruj dane rerankera |


### x jina reranker model

Zarządzanie modelem rerankera


- **Przykłady**:

Wypisz interaktywnie dostępne modele embeddingu

```sh
x jina reranker model ls
```

Ustaw model embeddingu na jina-reranker-v1-base-en

```sh
x jina reranker model set jina-reranker-v1-base-en
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x jina reranker model ls](#x-jina-reranker-model-ls) | Wypisz wszystkie dostępne modele rerankera |
| [x jina reranker model set](#x-jina-reranker-model-set) | Ustaw model rerankera |
| [x jina reranker model get](#x-jina-reranker-model-get) | Pobierz bieżący model rerankera |


### x jina reranker model ls

Wypisz wszystkie dostępne modele rerankera


- **Użycie**:

```sh
x jina reranker model ls
```

### x jina reranker model set

Ustaw model rerankera


- **Użycie**:

```sh
x jina reranker model set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa modelu |


### x jina reranker model get

Pobierz bieżący model rerankera


- **Użycie**:

```sh
x jina reranker model get
```

### x jina reranker generate

Wygeneruj dane rerankera


- **Przykłady**:

Podziel plik LICENSE separatorem '\n' i znajdź trzy zdania najbardziej podobne do reprezentacji wektorowej 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Sprawdzić, który z plików a i b jest najbardziej podobny do treści 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

- **Użycie**:

```sh
x jina reranker generate [FLAGS] [SUB_COMMAND]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-t`, `--top` | Liczba elementów do wyświetlenia |
| `--yml` | Wyświetl wyniki w formacie YAML |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x jina reranker generate -q](#x-jina-reranker-generate-q) | zapytane dane |
| [x jina reranker generate -s](#x-jina-reranker-generate-s) | separator |
| [x jina reranker generate -f](#x-jina-reranker-generate-f) | Pliki do wyszukania |


### x jina reranker generate -q

zapytane dane


- **Użycie**:

```sh
x jina reranker generate -q|--query
```

### x jina reranker generate -s

separator


- **Użycie**:

```sh
x jina reranker generate -s|--sep
```

### x jina reranker generate -f

Pliki do wyszukania


- **Użycie**:

```sh
x jina reranker generate -f|--file <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka do pliku |
