---
url: /pl/mod/ssh.md
---
# x ssh

Zapewnia rozszerzone połączenia SSH z wdrażaniem narzędzia x-cmd na hosty zdalne.

## Przykłady

Przykład: wdrożyć narzędzie x-cmd na zdalnym hoście

```sh
x ssh setup user@hostname
```

## Użycie

```sh
x ssh [SUB_COMMAND] <#1> <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Host |
| `#n` | rozszerza podpolecenie lub opcje `ssh` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ssh setup](/pl/mod/ssh/setup.md) | Wdróż narzędzie x-cmd na zdalnym hoście |
