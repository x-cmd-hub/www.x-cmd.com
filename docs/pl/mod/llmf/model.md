---
url: /pl/mod/llmf/model.md
---
# x llmf model

Zarządzanie modelami lokalnymi z pobieraniem, importem, eksportem i zapytaniem

## Przykłady

Przykład: wypisanie pobranych modeli lokalnych

```sh
x llmf model ls
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x llmf model default](#x-llmf-model-default) | Zarządzaj ustawieniami modelu domyślnego |
| [x llmf model ls](#x-llmf-model-ls) | Wypisz lokalnie pobrane modele |
| [x llmf model la](#x-llmf-model-la) | Interaktywnie przeglądaj wszystkie modele do pobrania (interfejs TUI) |
| [x llmf model info](#x-llmf-model-info) | Pokaż szczegółowe informacje o modelu |
| [x llmf model which](#x-llmf-model-which) | Sprawdź lokalną ścieżkę zapisu modelu |
| [x llmf model download](#x-llmf-model-download) | Pobierz wskazany model z repozytorium |
| [x llmf model export](#x-llmf-model-export) | Wyeksportuj model lokalny do wskazanego katalogu |
| [x llmf model import](#x-llmf-model-import) | Zaimportuj zewnętrzny plik GGUF jako model lokalny |
| [x llmf model remove](#x-llmf-model-remove) | Usuń lokalnie pobrany model |


### x llmf model default

Zarządzaj ustawieniami modelu domyślnego


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x llmf model default get](#x-llmf-model-default-get) | Pokaż bieżący model domyślny |
| [x llmf model default set](#x-llmf-model-default-set) | Ustaw model domyślny |


### x llmf model default get

Pokaż bieżący model domyślny


- **Użycie**:

```sh
x llmf model default get
```

### x llmf model default set

Ustaw model domyślny


- **Użycie**:

```sh
x llmf model default set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa modelu |


### x llmf model ls

Wypisz lokalnie pobrane modele


- **Użycie**:

```sh
x llmf model ls
```

### x llmf model la

Interaktywnie przeglądaj wszystkie modele do pobrania (interfejs TUI)


- **Użycie**:

```sh
x llmf model la
```

### x llmf model info

Pokaż szczegółowe informacje o modelu


- **Użycie**:

```sh
x llmf model info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa modelu |


### x llmf model which

Sprawdź lokalną ścieżkę zapisu modelu


- **Użycie**:

```sh
x llmf model which <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa modelu |


### x llmf model download

Pobierz wskazany model z repozytorium


- **Użycie**:

```sh
x llmf model download <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa modelu |


### x llmf model export

Wyeksportuj model lokalny do wskazanego katalogu


- **Przykłady**:

Wyeksportuj lokalny model llava/llama-3-8b-v1_1/int4.gguf do katalogu docelowego

```sh
x llmf model export llava/llama-3-8b-v1_1/int4.gguf path/to/target_directory
```

- **Użycie**:

```sh
x llmf model export <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa modelu |
| `#2` | Ścieżka katalogu docelowego |


### x llmf model import

Zaimportuj zewnętrzny plik GGUF jako model lokalny


- **Przykłady**:

Zaimportuj plik źródłowy jako model lokalny llava/llama-3-8b-v1_1/int4.gguf

```sh
x llmf model import path/to/source_file llava/llama-3-8b-v1_1/int4.gguf
```

- **Użycie**:

```sh
x llmf model import <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku źródłowego |
| `#2` | Nazwa modelu docelowego |


### x llmf model remove

Usuń lokalnie pobrany model


- **Użycie**:

```sh
x llmf model remove <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa modelu |
