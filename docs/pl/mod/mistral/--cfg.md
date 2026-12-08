---
url: /pl/mod/mistral/--cfg.md
---
# x mistral --cfg

Zarządzanie pozycjami konfiguracji, takimi jak apikey itp.

## Przykłady

Ustaw domyślny model na mistral-small.

```sh
x mistral --cfg model="mistral-small"
```

Wyświetl bieżącą konfigurację modułu mistral.

```sh
x mistral --cfg cat
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mistral --cfg cat](#x-mistral-cfg-cat) | Wyświetl pozycję konfiguracji |
| [x mistral --cfg apikey=](#x-mistral-cfg-apikey) | apikey |
| [x mistral --cfg model=](#x-mistral-cfg-model) | wybór modelu（domyślnie mistral-pro） |
| [x mistral --cfg maxtoken=](#x-mistral-cfg-maxtoken) | Ustaw maksymalną liczbę tokenów, opcjonalne |
| [x mistral --cfg set](#x-mistral-cfg-set) | Ustawianie konfiguracji mistral |
| [x mistral --cfg rm](#x-mistral-cfg-rm) | Usuń wskazaną pozycję konfiguracji |


### x mistral --cfg cat

Wyświetl pozycję konfiguracji


- **Użycie**:

```sh
x mistral --cfg cat
```

### x mistral --cfg apikey=

apikey


- **Użycie**:

```sh
x mistral --cfg apikey=
```

### x mistral --cfg model=

wybór modelu（domyślnie mistral-pro）


- **Użycie**:

```sh
x mistral --cfg model=
```

### x mistral --cfg maxtoken=

Ustaw maksymalną liczbę tokenów, opcjonalne


- **Użycie**:

```sh
x mistral --cfg maxtoken=
```

### x mistral --cfg set

Ustawianie konfiguracji mistral


- **Użycie**:

```sh
x mistral --cfg set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mistral --cfg set apikey=](#x-mistral-cfg-set-apikey) | apikey |
| [x mistral --cfg set model=](#x-mistral-cfg-set-model) | wybór modelu（domyślnie mistral-pro） |
| [x mistral --cfg set maxtoken=](#x-mistral-cfg-set-maxtoken) | Ustaw maksymalną liczbę tokenów, opcjonalne |


### x mistral --cfg set apikey=

apikey


- **Użycie**:

```sh
x mistral --cfg set apikey=
```

### x mistral --cfg set model=

wybór modelu（domyślnie mistral-pro）


- **Użycie**:

```sh
x mistral --cfg set model=
```

### x mistral --cfg set maxtoken=

Ustaw maksymalną liczbę tokenów, opcjonalne


- **Użycie**:

```sh
x mistral --cfg set maxtoken=
```

### x mistral --cfg rm

Usuń wskazaną pozycję konfiguracji


- **Użycie**:

```sh
x mistral --cfg rm
```