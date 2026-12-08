---
url: /pl/mod/umami/cfg.md
---
# x umami cfg

Zarządzanie konfiguracją modułu umami

## Użycie

```sh
x umami cfg|--cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x umami cfg cat](#x-umami-cfg-cat) | Wyświetl wpis konfiguracji |
| [x umami cfg set](#x-umami-cfg-set) | Konfiguruj moduł Umami |


### x umami cfg cat

Wyświetl wpis konfiguracji


- **Użycie**:

```sh
x umami cfg|--cfg cat
```

### x umami cfg set

Konfiguruj moduł Umami


- **Przykłady**:

Ustaw token dostępu

```sh
x umami cfg set token=<your-token>
```

Ustaw token i punkt końcowy

```sh
x umami cfg set token=<token> endpoint=<endpoint>
```

Ustaw token z profilem

```sh
x umami cfg set token=<token> --profile myprofile
```

Pokaż bieżącą konfigurację

```sh
x umami cfg cat
```

- **Użycie**:

```sh
x umami cfg|--cfg set <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |
