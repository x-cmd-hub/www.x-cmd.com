---
url: /pl/mod/tmux.md
---
# x tmux

Ulepszona nakładka na tmux, która upraszcza typowe zadania. Zapewnia wygodniejsze polecenia i rozsądne wartości domyślne dla tworzenia, zarządzania i przełączania sesji, okien oraz paneli w terminalu.


::: info Rozszerza opcje 'tmux'.
Więcej informacji znajdziesz w `tmux --help`.
:::

::: tip
Bez argumentów lub z `:session` używany jest quickenter — nic nie jest tworzone automatycznie; jeśli już istnieje, następuje bezpośrednie podłączenie.
:::


## Użycie

```sh
x tmux [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--setup` | Inicjuje konfigurację x-cmd tmux (uruchom raz przy pierwszym użyciu) |
| `--clear` | Usuwa linię bootstrapu x-cmd z ~/.tmux.conf |
| `--man` | Wyświetl podręcznik tmux |
| `--runmain` | Przekazuje pozostałe argumenty wprost do systemowego tmux |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tmux :](/pl/mod/tmux/:.md) | Szybkie wejście do sesji tmux (np. `:<session>`) |
| [x tmux load](/pl/mod/tmux/load.md) | Wczytaj układ tmux z pliku konfiguracyjnego JSON/YAML (domyślnie: ws.{yml,json} / tmux.{yml,json}) |
| [x tmux theme](/pl/mod/tmux/theme.md) | Zarządzaj motywami tmux (ls / use / unuse / current / --app) |
| [x tmux msg](/pl/mod/tmux/msg.md) | Skrót do natywnego 'display-message' w tmux |
| [x tmux pop](/pl/mod/tmux/pop.md) | Skrót do natywnego 'display-popup' w tmux |
| [x tmux src](/pl/mod/tmux/src.md) | Skrót do natywnego 'source-file' w tmux |
| [x tmux prompt](/pl/mod/tmux/prompt.md) | Skrót do natywnego 'command-prompt' w tmux |
| [x tmux confirm](/pl/mod/tmux/confirm.md) | Skrót do natywnego 'confirm-before' w tmux |
