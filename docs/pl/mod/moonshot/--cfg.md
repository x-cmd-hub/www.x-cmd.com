---
url: /pl/mod/moonshot/--cfg.md
---
# x moonshot --cfg

Zarządzanie elementami konfiguracji, takimi jak apikey itd.

## Przykłady

Ustaw domyślny model na kimi-k2-0711-preview.

```sh
x moonshot --cfg model="kimi-k2-0711-preview "
```

Wyświetl bieżącą konfigurację modułu moonshot.

```sh
x moonshot --cfg cat
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x moonshot --cfg cat](#x-moonshot-cfg-cat) | Wyświetl element konfiguracji |
| [x moonshot --cfg apikey=](#x-moonshot-cfg-apikey) | apikey |
| [x moonshot --cfg model=](#x-moonshot-cfg-model) | wybór modelu (domyślnie kimi-latest) |
| [x moonshot --cfg maxtoken=](#x-moonshot-cfg-maxtoken) | Ustaw maksymalną liczbę tokenów, nie jest wymagane |
| [x moonshot --cfg set](#x-moonshot-cfg-set) | Ustaw konfigurację moonshot |
| [x moonshot --cfg rm](#x-moonshot-cfg-rm) | Usuń wskazany element konfiguracji |


### x moonshot --cfg cat

Wyświetl element konfiguracji


- **Użycie**:

```sh
x moonshot --cfg|cfg cat
```

### x moonshot --cfg apikey=

apikey


- **Użycie**:

```sh
x moonshot --cfg|cfg apikey=
```

### x moonshot --cfg model=

wybór modelu (domyślnie kimi-latest)


- **Użycie**:

```sh
x moonshot --cfg|cfg model=
```

### x moonshot --cfg maxtoken=

Ustaw maksymalną liczbę tokenów, nie jest wymagane


- **Użycie**:

```sh
x moonshot --cfg|cfg maxtoken=
```

### x moonshot --cfg set

Ustaw konfigurację moonshot


- **Użycie**:

```sh
x moonshot --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x moonshot --cfg set apikey=](#x-moonshot-cfg-set-apikey) | apikey |
| [x moonshot --cfg set model=](#x-moonshot-cfg-set-model) | wybór modelu (domyślnie kimi-latest) |
| [x moonshot --cfg set maxtoken=](#x-moonshot-cfg-set-maxtoken) | Ustaw maksymalną liczbę tokenów, nie jest wymagane |


### x moonshot --cfg set apikey=

apikey


- **Użycie**:

```sh
x moonshot --cfg|cfg set apikey=
```

### x moonshot --cfg set model=

wybór modelu (domyślnie kimi-latest)


- **Użycie**:

```sh
x moonshot --cfg|cfg set model=
```

### x moonshot --cfg set maxtoken=

Ustaw maksymalną liczbę tokenów, nie jest wymagane


- **Użycie**:

```sh
x moonshot --cfg|cfg set maxtoken=
```

### x moonshot --cfg rm

Usuń wskazany element konfiguracji


- **Użycie**:

```sh
x moonshot --cfg|cfg rm
```