---
url: /pl/mod/kimi/--cfg.md
---
# x kimi --cfg

Zarządzanie konfiguracją, pozwala zarządzać apikey, domyślnym proxy dla żądań itp.

## Przykłady

Wyświetl bieżącą konfigurację modułu kimi.

```sh
x kimi --cfg cat
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x kimi --cfg cat](#x-kimi-cfg-cat) | Wyświetl elementy konfiguracji |
| [x kimi --cfg apikey=](#x-kimi-cfg-apikey) | apikey |
| [x kimi --cfg model=](#x-kimi-cfg-model) | Wybór modelu (domyślnie kimi-for-code) |
| [x kimi --cfg maxtoken=](#x-kimi-cfg-maxtoken) | Ustaw maksymalną liczbę tokenów, nie jest konieczne |
| [x kimi --cfg set](#x-kimi-cfg-set) | Skonfiguruj ustawienia kimi code |


### x kimi --cfg cat

Wyświetl elementy konfiguracji


- **Użycie**:

```sh
x kimi --cfg|cfg cat
```

### x kimi --cfg apikey=

apikey


- **Użycie**:

```sh
x kimi --cfg|cfg apikey=
```

### x kimi --cfg model=

Wybór modelu (domyślnie kimi-for-code)


- **Użycie**:

```sh
x kimi --cfg|cfg model=
```

### x kimi --cfg maxtoken=

Ustaw maksymalną liczbę tokenów, nie jest konieczne


- **Użycie**:

```sh
x kimi --cfg|cfg maxtoken=
```

### x kimi --cfg set

Skonfiguruj ustawienia kimi code


- **Użycie**:

```sh
x kimi --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x kimi --cfg set apikey=](#x-kimi-cfg-set-apikey) | apikey |
| [x kimi --cfg set model=](#x-kimi-cfg-set-model) | Wybór modelu (domyślnie kimi-for-code) |
| [x kimi --cfg set maxtoken=](#x-kimi-cfg-set-maxtoken) | Ustaw maksymalną liczbę tokenów, nie jest konieczne |


### x kimi --cfg set apikey=

apikey


- **Użycie**:

```sh
x kimi --cfg|cfg set apikey=
```

### x kimi --cfg set model=

Wybór modelu (domyślnie kimi-for-code)


- **Użycie**:

```sh
x kimi --cfg|cfg set model=
```

### x kimi --cfg set maxtoken=

Ustaw maksymalną liczbę tokenów, nie jest konieczne


- **Użycie**:

```sh
x kimi --cfg|cfg set maxtoken=
```