---
url: /pl/mod/fish.md
---
# x fish

fish (Friendly Interactive Shell) to inteligentna i przyjazna użytkownikowi powłoka wiersza poleceń.

Ten moduł głównie zapewnia obsługę wywoływania zestawu narzędzi x-cmd w powłoce fish; oraz dodaje funkcje takie jak wyszukiwanie na oficjalnej stronie ( fishshell.com ) , używanie bez instalacji (TODO) i generowanie poleceń fish za pomocą LLM.

## Przykłady

Wyszukać treści o alias w oficjalnej witrynie fishshell.com i wyświetlić wyniki wyszukiwania

```sh
x fish : alias
```

Zmodyfikuj plik $HOME/.config/fish/config.fish, aby wprowadzić zestaw narzędzi x-cmd do środowiska fish ; Po zakończeniu użytkownicy będą mogli używać zestawu narzędzi x-cmd w powłoce fish (polecenie x, polecenie c, @gpt, polecenie przecinek itd.)

```sh
x fish setup
```

## Użycie

```sh
x fish [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Rozszerza podpolecenia lub opcje `fish` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x fish setup](#x-fish-setup) | Wstrzyknąć x-cmd do środowiska fish |
| [x fish ddgo](#x-fish-ddgo) | Szukaj istotnych informacji w witrynie fishshell.com |


### x fish setup

Wstrzyknąć x-cmd do środowiska fish


- **Użycie**:

```sh
x fish setup|--setup
```

### x fish ddgo

Szukaj istotnych informacji w witrynie fishshell.com


- **Użycie**:

```sh
x fish ddgo|: <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | zawartość |
