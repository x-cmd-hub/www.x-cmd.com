---
url: /pl/mod/openai/--cfg.md
---
# x openai --cfg

Zarządzanie elementami konfiguracji, takimi jak klucz API, domyślny proxy i inne


::: info
- apikey: Ustaw klucz API OpenAI
- model: Ustaw model OpenAI
- maxtoken: Ustaw maksymalną liczbę tokenów dla GPT (opcjonalnie)
- proxy: Ustaw proxy sieciowe dla żądań API
:::


## Przykłady

Ustaw gpt-5.1 jako model domyślny.

```sh
x openai --cfg model="gpt-5.1"
```

Wyświetl bieżącą konfigurację modułu openai.

```sh
x openai --cfg cat
```

## Użycie

```sh
x openai --cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x openai --cfg clear](#x-openai-cfg-clear) | Wyczyść wszystkie ustawienia domyślne w bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji |
| [x openai --cfg cat](#x-openai-cfg-cat) | Wyświetl wszystkie bieżące wartości w sesji |


### x openai --cfg clear

Wyczyść wszystkie ustawienia domyślne w bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji


- **Użycie**:

```sh
x openai --cfg clear
```

### x openai --cfg cat

Wyświetl wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x openai --cfg cat
```