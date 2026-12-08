---
url: /pl/mod/jina/embedding.md
---
# x jina embedding

Reprezentowanie znaczenia tekstu za pomocą wektorów

## Przykłady

Wygeneruj dane wektorowe dla ciągu 'how are you'

```sh
x jina embed generate how are you
```

Wygeneruj dane wektorowe dla ciągu 'license file'

```sh
x jina embed generate --file license
```

Wygeneruj dane wektorowe dla ciągu "how are you" metodą strumieniową

```sh
echo how are you | x jina embed generate -
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x jina embedding model](#x-jina-embedding-model) | Zarządzanie modelem embeddingu |
| [x jina embedding generate](#x-jina-embedding-generate) | Wygeneruj dane embeddingu |


### x jina embedding model

Zarządzanie modelem embeddingu


- **Przykłady**:

Wypisz interaktywnie dostępne modele embeddingu

```sh
x jina embed model ls
```

Ustaw model embeddingu na jina-embeddings-v2-base-en

```sh
x jina embed model set jina-embeddings-v2-base-en
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x jina embedding model ls](#x-jina-embedding-model-ls) | Wypisz wszystkie dostępne modele embeddingu |
| [x jina embedding model set](#x-jina-embedding-model-set) | Ustaw model embeddingu |
| [x jina embedding model get](#x-jina-embedding-model-get) | Pobierz bieżący model embeddingu |


### x jina embedding model ls

Wypisz wszystkie dostępne modele embeddingu


- **Użycie**:

```sh
x jina embedding|embed model ls
```

### x jina embedding model set

Ustaw model embeddingu


- **Użycie**:

```sh
x jina embedding|embed model set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa modelu |


### x jina embedding model get

Pobierz bieżący model embeddingu


- **Użycie**:

```sh
x jina embedding|embed model get
```

### x jina embedding generate

Wygeneruj dane embeddingu


- **Przykłady**:

Wygeneruj dane wektorowe dla ciągu 'how are you'

```sh
x jina embed generate how are you
```

Wygeneruj dane wektorowe dla ciągu 'license file'

```sh
x jina embed generate --file license
```

- **Użycie**:

```sh
x jina embedding|embed generate [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-d`, `--data` |  | Tekst, z którego generowane są dane embeddingu |
| `-f`, `--file` |  | Użyj zawartości pliku jako tekstu generującego dane embeddingu |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yml` | Wyświetl wyniki w formacie YAML |
