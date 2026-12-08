---
url: /pl/mod/elv.md
---
# x elv

elvish to nowa powłoka napisana w Go, odpowiednia dla użytkowników, którzy chcą wykonywać złożoną manipulację danymi i interakcję w wierszu poleceń.

Ten moduł głównie zapewnia obsługę wywoływania zestawu narzędzi x-cmd w elvish; a także dodaje funkcje takie jak wyszukiwanie na oficjalnej stronie ( elv.sh ) , korzystanie bez instalacji oraz generowanie poleceń elvish za pomocą LLM.

## Przykłady

Wprowadzenie zestawu narzędzi x-cmd (w tym polecenia x, polecenia c, @gpt, polecenia przecinek itd.) do środowiska elvish.

```sh
x elv --setup
```

Szukaj w witrynie elv.sh treści związanej z "alias" i wyświetlaj wyniki w interaktywnym formacie tabeli.

```sh
x elv : alias
```

Uruchom elvish. Jeśli elvish nie jest jeszcze zainstalowany lokalnie, zostanie automatycznie zainstalowany i użyty za pośrednictwem systemu pakietów x-cmd (ten proces nie wpłynie na zmienne środowiskowe ani zależności).

```sh
x elv
```

## Użycie

```sh
x elv [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | rozszerza podkomendę lub opcje `elvish` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x elv setup](#x-elv-setup) | Wstrzyknij zestaw narzędzi x-cmd do środowiska elvish, domyślnie jest to all. |
| [x elv ddgo](#x-elv-ddgo) | Szukaj wskazanej treści w witrynie elv.sh |


### x elv setup

Wstrzyknij zestaw narzędzi x-cmd do środowiska elvish, domyślnie jest to all.


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x elv setup all](#x-elv-setup-all) | (Domyślnie) Wprowadź zestaw narzędzi x-cmd do środowiska elvish jednym kliknięciem (wprowadź pliki a.elv i x.elv z katalogu lib) i zmień plik $HOME/.config/elvish/rc.elv, aby wprowadzić zestaw narzędzi x-cmd. |
| [x elv setup mod](#x-elv-setup-mod) | Wstrzyknij tylko rozszerzony moduł x-cmd do środowiska elvish (wprowadź pliki a.elv i x.elv z katalogu lib), ale nie wprowadzaj go automatycznie do rc.elv (wprowadź tylko pliki a.elv i x.elv z katalogu lib). |
| [x elv setup rc](#x-elv-setup-rc) | Zmień tylko plik $HOME/.config/elvish/rc.elv, aby wprowadzić zestaw narzędzi x-cmd (pliki a.elv i x.elv w katalogu lib nie zostaną wprowadzone automatycznie). |


### x elv setup all

(Domyślnie) Wprowadź zestaw narzędzi x-cmd do środowiska elvish jednym kliknięciem (wprowadź pliki a.elv i x.elv z katalogu lib) i zmień plik $HOME/.config/elvish/rc.elv, aby wprowadzić zestaw narzędzi x-cmd.


- **Użycie**:

```sh
x elv setup|--setup all
```

### x elv setup mod

Wstrzyknij tylko rozszerzony moduł x-cmd do środowiska elvish (wprowadź pliki a.elv i x.elv z katalogu lib), ale nie wprowadzaj go automatycznie do rc.elv (wprowadź tylko pliki a.elv i x.elv z katalogu lib).


- **Użycie**:

```sh
x elv setup|--setup mod
```

### x elv setup rc

Zmień tylko plik $HOME/.config/elvish/rc.elv, aby wprowadzić zestaw narzędzi x-cmd (pliki a.elv i x.elv w katalogu lib nie zostaną wprowadzone automatycznie).


- **Użycie**:

```sh
x elv setup|--setup rc
```

### x elv ddgo

Szukaj wskazanej treści w witrynie elv.sh


- **Użycie**:

```sh
x elv ddgo|: <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | treść |
