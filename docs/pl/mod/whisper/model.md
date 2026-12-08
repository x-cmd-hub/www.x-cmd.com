---
url: /pl/mod/whisper/model.md
---
# x whisper model

Zarządzanie modelami lokalnymi

## Przykłady

Sprawdź lokalizację przechowywania modelu

```sh
x whisper model which <model name>
```

Wyeksportuj model base do katalogu model/test

```sh
x whisper model export base model/test
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x whisper model ls](#x-whisper-model-ls) | Wypisz wszystkie modele do pobrania |
| [x whisper model which](#x-whisper-model-which) | Sprawdź lokalizację przechowywania modelu |
| [x whisper model download](#x-whisper-model-download) | Pobierz wskazany model |
| [x whisper model export](#x-whisper-model-export) | Wyeksportuj wskazany model |
| [x whisper model import](#x-whisper-model-import) | Zaimportuj wskazany model |
| [x whisper model rm](#x-whisper-model-rm) | Usuń wskazany model |


### x whisper model ls

Wypisz wszystkie modele do pobrania


- **Użycie**:

```sh
x whisper model ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyjście w formacie JSON |
| `--csv` | Wyjście w formacie CSV |


### x whisper model which

Sprawdź lokalizację przechowywania modelu


- **Użycie**:

```sh
x whisper model which <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa modelu |


### x whisper model download

Pobierz wskazany model


- **Użycie**:

```sh
x whisper model download <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa modelu |


### x whisper model export

Wyeksportuj wskazany model


- **Użycie**:

```sh
x whisper model export <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa modelu |
| `#2` | Ścieżka do pliku |


### x whisper model import

Zaimportuj wskazany model


- **Użycie**:

```sh
x whisper model import <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku |
| `#2` | Nazwa modelu |


### x whisper model rm

Usuń wskazany model


- **Użycie**:

```sh
x whisper model rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa modelu |
