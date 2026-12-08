---
url: /pl/mod/shortcut.md
---
# x shortcut

Jednorazowa konfiguracja, trwały efekt. Obsługuje ash, bash, csh, dash, elvish, fish, nu, xonsh i inne.

Ustawiaj krótkie nazwy zamiast długich poleceń, na przykład `xd` dla `x docker` czy `ll` dla `ls -lah`.


::: tip
- Skróty są przechowywane w pliku konfiguracyjnym YAML i kompilowane do kodu dla konkretnej powłoki
- Użyj `x shortcut set --x-cmd <cmd>`, aby utworzyć skróty zintegrowane z x-cmd
- Użyj `x shortcut compile <shell>`, aby wygenerować kod aliasów dla konkretnej powłoki
- Użyj `x shortcut ls`, aby wyświetlić wszystkie skróty
:::


## Przykłady

Ustaw xd jako skrót dla x docker

```sh
x shortcut set --x-cmd docker xd
```

Ustaw ll jako skrót dla ls -lah

```sh
x shortcut set --cmd 'ls -lah' ll
```

Wypisz wszystkie skróty

```sh
x shortcut ls
```

Wyświetl konfigurację w formie czytelnej dla człowieka

```sh
x shortcut get --format human <name>
```

Usuń skrót mac

```sh
x shortcut unset mac
```

Włącz skrót mac

```sh
x shortcut enable mac
```

Wyłącz skrót mac

```sh
x shortcut disable mac
```

Zmień nazwę skrótu m na mcli

```sh
x shortcut rename m mcli
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shortcut set](/pl/mod/shortcut/set.md) | Ustaw nazwę skrótu i docelowy ciąg poleceń |
| [x shortcut unset](/pl/mod/shortcut/unset.md) | Usuń skrót |
| [x shortcut get](/pl/mod/shortcut/get.md) | Pobierz zawartość konfiguracji skrótów |
| [x shortcut cat](/pl/mod/shortcut/cat.md) | Wyświetl zawartość pliku konfiguracji skrótów |
| [x shortcut init](/pl/mod/shortcut/init.md) | Zainicjuj dostępne skróty dla bieżącego środowiska |
| [x shortcut ls](/pl/mod/shortcut/ls.md) | Wypisz wszystkie skróty |
| [x shortcut rename](/pl/mod/shortcut/rename.md) | Zmień nazwę skrótu |
| [x shortcut disable](/pl/mod/shortcut/disable.md) | Wyłącz skróty |
| [x shortcut enable](/pl/mod/shortcut/enable.md) | Włącz skróty |
| [x shortcut compile](/pl/mod/shortcut/compile.md) | Skompiluj konfigurację skrótów do plików kodu dla konkretnej powłoki |
| [x shortcut default](/pl/mod/shortcut/default.md) | Przywróć używanie domyślnego pliku konfiguracji skrótów |
| [x shortcut default_merge](/pl/mod/shortcut/default_merge.md) | Scal z domyślnym plikiem konfiguracji skrótów |
