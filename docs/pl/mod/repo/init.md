---
url: /pl/mod/repo/init.md
---
# x repo init

Przenosi puste repozytorium bare ze stanu niezainicjowanego do zainicjowanego: gdy brakuje bare, tworzy go (klonuje zdalne, jeśli jest dostępne, w przeciwnym razie tworzy lokalne), tworzy minimalny README, wykonuje commit, wypycha do main, a następnie dołącza domyślny worktree

## Użycie

```sh
x repo init [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-h` | Pokaż pomoc dla init |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x repo init id](#x-repo-init-id) | Id repozytorium (np. x-bash/repo); bare jest tworzony na żądanie, gdy go nie ma |


### x repo init id

Id repozytorium (np. x-bash/repo); bare jest tworzony na żądanie, gdy go nie ma


- **Użycie**:

```sh
x repo init id
```