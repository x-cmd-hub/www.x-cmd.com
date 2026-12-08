---
url: /pl/mod/gh/action-run.md
---
# x gh action run

Zarządzanie uruchomieniami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh action run ls](#x-gh-action-run-ls) | Interaktywny interfejs wyświetla informacje o przebiegach przepływów pracy |
| [x gh action run ll](#x-gh-action-run-ll) | Wypisuje informacje o przebiegach przepływów pracy w repozytorium. |
| [x gh action run info](#x-gh-action-run-info) | Pobierz informacje o przebiegu przepływu pracy |
| [x gh action run view](#x-gh-action-run-view) | Wypisuje podsumowanie zadań dla przebiegu przepływu pracy |
| [x gh action run cancel](#x-gh-action-run-cancel) | Anuluje przebieg przepływu pracy |
| [x gh action run rerun](#x-gh-action-run-rerun) | Uruchamia ponownie przebieg przepływu pracy |
| [x gh action run browse](#x-gh-action-run-browse) | Otwórz przebiegi przepływów pracy w przeglądarce |
| [x gh action run log](#x-gh-action-run-log) | Wyświetl dziennik przebiegów przepływów pracy |


### x gh action run ls

Interaktywny interfejs wyświetla informacje o przebiegach przepływów pracy


- **Przykłady**:

Interaktywna tabela wyświetlająca przepływy pracy repozytorium x-cmd/xx

```sh
x gh action run ls -r x-cmd/xx
```

- **Użycie**:

```sh
x gh action run ls
```

### x gh action run ll

Wypisuje informacje o przebiegach przepływów pracy w repozytorium.


- **Przykłady**:

Tabela terminalowa wyświetlająca przepływy pracy repozytorium x-cmd/xx

```sh
x gh action run ll -r x-cmd/xx
```

- **Użycie**:

```sh
x gh action run ll
```

### x gh action run info

Pobierz informacje o przebiegu przepływu pracy


- **Przykłady**:

Wyświetla informacje o przebiegu o ID 9458657731 w repozytorium x-cmd/xx

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **Użycie**:

```sh
x gh action run info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przebiegu (uzyskaj za pomocą `x gh action run ls`) |


### x gh action run view

Wypisuje podsumowanie zadań dla przebiegu przepływu pracy


- **Przykłady**:

Wyświetla informacje o zadaniach dla przebiegu przepływu pracy o ID 9458657731 w repozytorium x-cmd/xx

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **Użycie**:

```sh
x gh action run view|v <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przebiegu (uzyskaj za pomocą `x gh action run ls`) |


### x gh action run cancel

Anuluje przebieg przepływu pracy


- **Przykłady**:

Anuluje informacje o zadaniach dla przebiegu przepływu pracy o ID 9458657731 w repozytorium x-cmd/xx

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **Użycie**:

```sh
x gh action run cancel <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przebiegu (uzyskaj za pomocą `x gh action run ls`) |


### x gh action run rerun

Uruchamia ponownie przebieg przepływu pracy


- **Przykłady**:

Uruchamia ponownie informacje o zadaniach dla przebiegu przepływu pracy o ID 9458657731 w repozytorium x-cmd/xx

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **Użycie**:

```sh
x gh action run rerun <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przebiegu (uzyskaj za pomocą `x gh action run ls`) |


### x gh action run browse

Otwórz przebiegi przepływów pracy w przeglądarce


- **Przykłady**:

Otwórz w przeglądarce internetowej informacje o zadaniach dla przebiegu przepływu pracy o ID `9458657731` w repozytorium `x-cmd/xx`.

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **Użycie**:

```sh
x gh action run browse|b <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przebiegu (uzyskaj za pomocą `x gh action run ls`) |


### x gh action run log

Wyświetl dziennik przebiegów przepływów pracy


- **Przykłady**:

Wyświetla logi uruchomienia dla przebiegu przepływu pracy o ID 9458657731 w repozytorium x-cmd/xx.

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **Użycie**:

```sh
x gh action run log <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przebiegu (uzyskaj za pomocą `x gh action run ls`) |
