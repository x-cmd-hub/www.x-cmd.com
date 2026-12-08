---
url: /pl/mod/advise/autoload.md
---
# x advise autoload

Zarządzanie trybem automatycznego wczytywania uzupełniania poleceń x-cmd


::: tip auto: automatyczne wczytywanie (domyślnie). Przed wczytaniem x-cmd/advise i bash/zsh-completion sprawdza, czy bash/zsh-completion i carapace są już wczytane, aby uzupełnianie x-cmd ich nie nadpisało.
all: wczytuje wszystkie uzupełniania, w tym polecenia x-cmd, a także x-cmd/advise i bash/zsh-completion.

x: wczytuje tylko uzupełnianie poleceń x-cmd, bez wczytywania x-cmd/advise i bash/zsh-completion.

never: wyłącza wszystkie funkcje uzupełniania poleceń x-cmd.
:::


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x advise autoload get](#x-advise-autoload-get) | Pobierz bieżący tryb automatycznego wczytywania (domyślnie auto) |
| [x advise autoload set](#x-advise-autoload-set) | Ustaw bieżący tryb automatycznego wczytywania |


### x advise autoload get

Pobierz bieżący tryb automatycznego wczytywania (domyślnie auto)


- **Użycie**:

```sh
x advise autoload get
```

### x advise autoload set

Ustaw bieżący tryb automatycznego wczytywania


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x advise autoload set auto](#x-advise-autoload-set-auto) | Automatyczne wczytywanie (domyślnie). Przed wczytaniem x-cmd/advise i bash/zsh-completion sprawdza, czy bash/zsh-completion i carapace są już wczytane, aby uzupełnianie x-cmd ich nie nadpisało |
| [x advise autoload set all](#x-advise-autoload-set-all) | Wczytuje wszystkie uzupełniania, w tym polecenia x-cmd, a także x-cmd/advise i bash/zsh-completion |
| [x advise autoload set x](#x-advise-autoload-set-x) | Wczytuje tylko uzupełnianie poleceń x-cmd, bez wczytywania x-cmd/advise i bash/zsh-completion |
| [x advise autoload set never](#x-advise-autoload-set-never) | Wyłącza wszystkie funkcje uzupełniania poleceń x-cmd |


### x advise autoload set auto

Automatyczne wczytywanie (domyślnie). Przed wczytaniem x-cmd/advise i bash/zsh-completion sprawdza, czy bash/zsh-completion i carapace są już wczytane, aby uzupełnianie x-cmd ich nie nadpisało


- **Użycie**:

```sh
x advise autoload set auto
```

### x advise autoload set all

Wczytuje wszystkie uzupełniania, w tym polecenia x-cmd, a także x-cmd/advise i bash/zsh-completion


- **Użycie**:

```sh
x advise autoload set all
```

### x advise autoload set x

Wczytuje tylko uzupełnianie poleceń x-cmd, bez wczytywania x-cmd/advise i bash/zsh-completion


- **Użycie**:

```sh
x advise autoload set x
```

### x advise autoload set never

Wyłącza wszystkie funkcje uzupełniania poleceń x-cmd


- **Użycie**:

```sh
x advise autoload set never
```