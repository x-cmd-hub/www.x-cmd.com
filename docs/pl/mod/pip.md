---
url: /pl/mod/pip.md
---
# x pip

Ulepszone polecenie pip


::: info Rozszerza opcje 'pip'.
Zobacz oficjalną stronę https://pip.pypa.io/en/stable/.

Więcej informacji znajdziesz w `x pip help`.
:::


## Użycie

```sh
x pip [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | rozszerza podpolecenia lub opcje `pip` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pip --nv](#x-pip-nv) | Użyj interaktywnego interfejsu, aby wybrać aplikacje do instalacji |
| [x pip install](#x-pip-install) | Zainstaluj pakiety |
| [x pip audit](#x-pip-audit) | Przeskanuj środowisko Python w poszukiwaniu pakietów ze znanymi podatnościami |


### x pip --nv

Użyj interaktywnego interfejsu, aby wybrać aplikacje do instalacji


- **Użycie**:

```sh
x pip --nv
```

### x pip install

Zainstaluj pakiety


- **Użycie**:

```sh
x pip install <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa aplikacji |


### x pip audit

Przeskanuj środowisko Python w poszukiwaniu pakietów ze znanymi podatnościami


- **Użycie**:

```sh
x pip audit
```