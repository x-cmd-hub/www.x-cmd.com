---
url: /pl/mod/ossinsight/cfg.md
---
# x ossinsight cfg

Zarządzanie konfiguracją modułu ossinsight

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ossinsight cfg get](#x-ossinsight-cfg-get) | Pobierz element konfiguracji |
| [x ossinsight cfg set](#x-ossinsight-cfg-set) | Skonfiguruj moduł OSSInsight |
| [x ossinsight cfg ls](#x-ossinsight-cfg-ls) | Wypisz całą bieżącą konfigurację |


### x ossinsight cfg get

Pobierz element konfiguracji


- **Użycie**:

```sh
x ossinsight cfg|--cfg get
```

### x ossinsight cfg set

Skonfiguruj moduł OSSInsight


- **Użycie**:

```sh
x ossinsight cfg|--cfg set
```

### x ossinsight cfg ls

Wypisz całą bieżącą konfigurację


- **Przykłady**:

Pokaż bieżącą konfigurację

```sh
x ossinsight cfg ls
```

Pokaż konfigurację endpointu

```sh
x ossinsight cfg get endpoint
```

- **Użycie**:

```sh
x ossinsight cfg|--cfg ls
```