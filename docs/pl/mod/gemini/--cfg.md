---
url: /pl/mod/gemini/--cfg.md
---
# x gemini --cfg

Zarządzaj elementami konfiguracji, takimi jak apikey itp.


::: info
- apikey: ustaw klucz API dla klucza gemini
- model: ustaw model Gemini AI
- temperature: ustaw losowość generowania tekstu Gemini AI
- proxy: ustaw proxy sieciowe dla żądań API
:::


## Przykłady

Ustaw domyślny model na gemini-3-pro-preview.

```sh
x gemini --cfg model="gemini-3-pro-preview"
```

Wyświetl bieżącą konfigurację modułu gemini.

```sh
x gemini --cfg cat
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gemini --cfg cat](#x-gemini-cfg-cat) | Wyświetl element konfiguracji |
| [x gemini --cfg apikey=](#x-gemini-cfg-apikey) | apikey |
| [x gemini --cfg model=](#x-gemini-cfg-model) | wybór modelu |
| [x gemini --cfg proxy=](#x-gemini-cfg-proxy) | ustaw proxy |
| [x gemini --cfg endpoint=](#x-gemini-cfg-endpoint) | Punkt końcowy API. [domyślnie: https://generativelanguage.googleapis.com] |
| [x gemini --cfg set](#x-gemini-cfg-set) | Ustawianie konfiguracji gemini |
| [x gemini --cfg rm](#x-gemini-cfg-rm) | Usuń wskazaną pozycję konfiguracji |


### x gemini --cfg cat

Wyświetl element konfiguracji


- **Użycie**:

```sh
x gemini --cfg cat
```

### x gemini --cfg apikey=

apikey


- **Użycie**:

```sh
x gemini --cfg apikey=
```

### x gemini --cfg model=

wybór modelu


- **Użycie**:

```sh
x gemini --cfg model=
```

### x gemini --cfg proxy=

ustaw proxy


- **Użycie**:

```sh
x gemini --cfg proxy=
```

### x gemini --cfg endpoint=

Punkt końcowy API. [domyślnie: https://generativelanguage.googleapis.com]


- **Użycie**:

```sh
x gemini --cfg endpoint=
```

### x gemini --cfg set

Ustawianie konfiguracji gemini


- **Użycie**:

```sh
x gemini --cfg set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy` &#124; `endpoint=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gemini --cfg set apikey=](#x-gemini-cfg-set-apikey) | Osobisty token dostępu |
| [x gemini --cfg set model=](#x-gemini-cfg-set-model) | wybór modelu |
| [x gemini --cfg set proxy=](#x-gemini-cfg-set-proxy) | Konfiguracja proxy |
| [x gemini --cfg set endpoint=](#x-gemini-cfg-set-endpoint) | Punkt końcowy API. [domyślnie: https://generativelanguage.googleapis.com] |


### x gemini --cfg set apikey=

Osobisty token dostępu


- **Użycie**:

```sh
x gemini --cfg set apikey=
```

### x gemini --cfg set model=

wybór modelu


- **Użycie**:

```sh
x gemini --cfg set model=
```

### x gemini --cfg set proxy=

Konfiguracja proxy


- **Użycie**:

```sh
x gemini --cfg set proxy=
```

### x gemini --cfg set endpoint=

Punkt końcowy API. [domyślnie: https://generativelanguage.googleapis.com]


- **Użycie**:

```sh
x gemini --cfg set endpoint=
```

### x gemini --cfg rm

Usuń wskazaną pozycję konfiguracji


- **Użycie**:

```sh
x gemini --cfg rm
```