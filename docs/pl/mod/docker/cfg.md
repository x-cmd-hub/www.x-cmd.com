---
url: /pl/mod/docker/cfg.md
---
# x docker cfg

Zarządzaj plikami konfiguracji i preferencjami związanymi z modułem Docker

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker cfg clear](#x-docker-cfg-clear) | Wyczyść wszystkie domyślne wartości sesji i przywróć domyślne wartości z pliku konfiguracji |
| [x docker cfg cat](#x-docker-cfg-cat) | Pokaż wszystkie bieżące domyślne wartości sesji |
| [x docker cfg set](#x-docker-cfg-set) | Ustaw domyślne wartości dla bieżącej sesji Docker używane przez moduł |


### x docker cfg clear

Wyczyść wszystkie domyślne wartości sesji i przywróć domyślne wartości z pliku konfiguracji


- **Użycie**:

```sh
x docker cfg|--cfg clear
```

### x docker cfg cat

Pokaż wszystkie bieżące domyślne wartości sesji


- **Użycie**:

```sh
x docker cfg|--cfg cat
```

### x docker cfg set

Ustaw domyślne wartości dla bieżącej sesji Docker używane przez moduł


- **Użycie**:

```sh
x docker cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x docker cfg set refitcnmirror=](#x-docker-cfg-set-refitcnmirror) | Użyj chińskiego lustra podczas przebudowy obrazu (włącz lub wyłącz) |
| [x docker cfg set snapdefault=](#x-docker-cfg-set-snapdefault) | Domyślny obraz używany do wykonania opartego na snap |


### x docker cfg set refitcnmirror=

Użyj chińskiego lustra podczas przebudowy obrazu (włącz lub wyłącz)


- **Użycie**:

```sh
x docker cfg|--cfg set refitcnmirror=
```

### x docker cfg set snapdefault=

Domyślny obraz używany do wykonania opartego na snap


- **Użycie**:

```sh
x docker cfg|--cfg set snapdefault=
```