---
url: /pl/mod/mac/alias.md
---
# x mac alias

Ustaw alias dla polecenia `x mac`

## Przykłady

Włącz funkcję aliasu, ustaw ją na mcli i od tej pory używaj mcli zamiast x mac

```sh
x mac alias enable mcli
```

Włącz funkcję aliasu; jeśli nie podano parametru, wartością domyślną jest m i od tej pory możesz używać m zamiast x mac

```sh
x mac alias enable
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac alias status](#x-mac-alias-status) | Sprawdź bieżący stan aliasu polecenia `x mac` |
| [x mac alias enable](#x-mac-alias-enable) | Ustaw i włącz alias dla polecenia `x mac` |
| [x mac alias disable](#x-mac-alias-disable) | Wyłącz ustawiony alias |


### x mac alias status

Sprawdź bieżący stan aliasu polecenia `x mac`


- **Użycie**:

```sh
x mac alias status
```

### x mac alias enable

Ustaw i włącz alias dla polecenia `x mac`


- **Użycie**:

```sh
x mac alias enable <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | alias |


### x mac alias disable

Wyłącz ustawiony alias


- **Użycie**:

```sh
x mac alias disable
```