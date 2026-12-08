---
url: /pl/mod/docker/cur.md
---
# x docker cur

Zarządzaj wartościami domyślnymi bieżącej sesji Docker

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker cur set](#x-docker-cur-set) | Ustaw domyślne wartości dla bieżącej sesji Docker używane przez moduł |


### x docker cur set

Ustaw domyślne wartości dla bieżącej sesji Docker używane przez moduł


- **Użycie**:

```sh
x docker cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x docker cur set refitcnmirror=](#x-docker-cur-set-refitcnmirror) | Użyj chińskiego lustra podczas przebudowy obrazu (włącz lub wyłącz) |
| [x docker cur set snapdefault=](#x-docker-cur-set-snapdefault) | Domyślny obraz używany do wykonania opartego na snap |


### x docker cur set refitcnmirror=

Użyj chińskiego lustra podczas przebudowy obrazu (włącz lub wyłącz)


- **Użycie**:

```sh
x docker cur|--cur set refitcnmirror=
```

### x docker cur set snapdefault=

Domyślny obraz używany do wykonania opartego na snap


- **Użycie**:

```sh
x docker cur|--cur set snapdefault=
```