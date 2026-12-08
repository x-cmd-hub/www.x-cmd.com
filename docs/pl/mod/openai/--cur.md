---
url: /pl/mod/openai/--cur.md
---
# x openai --cur

Zarządzanie wartościami domyślnymi bieżącej sesji


::: info
- apikey: Ustaw klucz API GPT
- model: Ustaw model GPT
- maxtoken: Ustaw maksymalną liczbę tokenów dla GPT
- proxy: Ustaw proxy sieciowe dla żądań API
:::


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x openai --cur set](#x-openai-cur-set) | Ustaw konfigurację OpenAI |


### x openai --cur set

Ustaw konfigurację OpenAI


- **Użycie**:

```sh
x openai --cur set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x openai --cur set apikey=](#x-openai-cur-set-apikey) | Klucz API |
| [x openai --cur set model=](#x-openai-cur-set-model) | Wybór modelu |
| [x openai --cur set proxy=](#x-openai-cur-set-proxy) | Ustaw proxy |
| [x openai --cur set maxtoken=](#x-openai-cur-set-maxtoken) | Ustaw maksymalną liczbę tokenów (opcjonalnie) |
| [x openai --cur set endpoint=](#x-openai-cur-set-endpoint) | Ustaw punkt końcowy |


### x openai --cur set apikey=

Klucz API


- **Użycie**:

```sh
x openai --cur set apikey=
```

### x openai --cur set model=

Wybór modelu


- **Użycie**:

```sh
x openai --cur set model=
```

### x openai --cur set proxy=

Ustaw proxy


- **Użycie**:

```sh
x openai --cur set proxy=
```

### x openai --cur set maxtoken=

Ustaw maksymalną liczbę tokenów (opcjonalnie)


- **Użycie**:

```sh
x openai --cur set maxtoken=
```

### x openai --cur set endpoint=

Ustaw punkt końcowy


- **Użycie**:

```sh
x openai --cur set endpoint=
```