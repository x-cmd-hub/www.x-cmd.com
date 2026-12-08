---
url: /pl/mod/gh/repo-topic.md
---
# x gh repo topic

zarządzanie tematami repozytorium

## Przykłady

Wypisz wszystkie tematy repozytorium x-cmd/x-cmd

```sh
x gh repo topic add -r user/x-cmd bug
```

Dodaje temat bug do repozytorium x-cmd

```sh
x gh repo topic ls -r x-cmd/x-cmd
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo topic ls](#x-gh-repo-topic-ls) | Wypisz wszystkie tematy repozytorium |
| [x gh repo topic add](#x-gh-repo-topic-add) | dodaj tematy do repozytorium |
| [x gh repo topic replace](#x-gh-repo-topic-replace) | Zastąp wszystkie tematy repozytorium |


### x gh repo topic ls

Wypisz wszystkie tematy repozytorium


- **Użycie**:

```sh
x gh repo topic ls
```

### x gh repo topic add

dodaj tematy do repozytorium


- **Użycie**:

```sh
x gh repo topic add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Tematy do dodania do repozytorium (oddzielone ,) |


### x gh repo topic replace

Zastąp wszystkie tematy repozytorium


- **Użycie**:

```sh
x gh repo topic replace <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Tematy, którymi zastąpić tematy w repozytorium (oddzielone ,) |
