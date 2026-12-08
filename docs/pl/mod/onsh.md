---
url: /pl/mod/onsh.md
---
# x onsh

xonsh to powłoka sterowana przez Pythona, która pozwala użytkownikom mieszać polecenia Pythona i powłoki w wierszu poleceń.

Ten moduł głównie zapewnia obsługę wywoływania zestawu narzędzi x-cmd w xonsh; a także dodaje funkcje takie jak wyszukiwanie w oficjalnej witrynie ( xon.sh ) , korzystanie bez instalacji oraz generowanie poleceń xonsh za pomocą LLM.


::: tip W xonsh, ponieważ `@<name>` jest interpretowane jako adnotacja, gdy nie podano argumentów (np. `@gemini`), xonsh czeka na udekorowanie funkcji.
Użytkownicy mogą wpisać `;`, aby uniknąć tego problemu, na przykład `@gemini ;`.
:::


## Przykłady

Zmień plik $HOME/.xonshrc, aby wprowadzić zestaw narzędzi x-cmd (w tym polecenie x, polecenie c, @gpt, polecenie przecinek itd.) do środowiska xonsh.

```sh
x onsh setup
```

Szukaj w witrynie xon.sh treści powiązanych z "alias" i wyświetlaj wyniki w interaktywnym formacie tabeli.

```sh
x onsh : alias
```

Uruchom xonsh. Jeśli xonsh nie jest jeszcze zainstalowany lokalnie, zostanie automatycznie zainstalowany i użyty przez system pakietów x-cmd (ten proces nie wpłynie na zmienne środowiskowe ani zależności).

```sh
x onsh
```

## Użycie

```sh
x onsh [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Rozszerza podkomendę lub opcje `xonsh` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x onsh setup](#x-onsh-setup) | Zmień plik $HOME/.xonshrc, aby wprowadzić zestaw narzędzi x-cmd do środowiska xonsh |
| [x onsh ddgo](#x-onsh-ddgo) | Szukaj wskazanej treści w witrynie xon.sh |


### x onsh setup

Zmień plik $HOME/.xonshrc, aby wprowadzić zestaw narzędzi x-cmd do środowiska xonsh


- **Użycie**:

```sh
x onsh setup|--setup
```

### x onsh ddgo

Szukaj wskazanej treści w witrynie xon.sh


- **Użycie**:

```sh
x onsh ddgo|: <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | treść |
