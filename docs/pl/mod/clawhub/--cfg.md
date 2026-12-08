---
url: /pl/mod/clawhub/--cfg.md
---
# x clawhub --cfg

Zarządzanie elementami konfiguracji (podgląd/ustawienie/usunięcie)

## Przykłady

Wyświetla bieżącą konfigurację modułu clawhub.

```sh
x clawhub --cfg cat
```

Przełącz się z powrotem na główną stronę (przydatne, gdy synchronizacja lustra się opóźnia)

```sh
x clawhub --cfg endpoint="https://clawhub.ai"
```

## Użycie

```sh
x clawhub --cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x clawhub --cfg clear](#x-clawhub-cfg-clear) | Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartość domyślną rekordu konfiguracji |
| [x clawhub --cfg cat](#x-clawhub-cfg-cat) | Wypisuje wszystkie bieżące wartości w sesji |


### x clawhub --cfg clear

Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartość domyślną rekordu konfiguracji


- **Użycie**:

```sh
x clawhub --cfg clear
```

### x clawhub --cfg cat

Wypisuje wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x clawhub --cfg cat
```