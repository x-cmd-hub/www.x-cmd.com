---
url: /pl/mod/gl/repo-mr.md
---
# x gl repo mr

Zarządzanie żądaniami scalenia w repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl repo mr ls](#x-gl-repo-mr-ls) | Lista żądań scalenia projektu |
| [x gl repo mr create](#x-gl-repo-mr-create) | Utwórz żądania scalenia projektu |
| [x gl repo mr edit](#x-gl-repo-mr-edit) | Edytuj żądania scalenia projektu |
| [x gl repo mr merge](#x-gl-repo-mr-merge) | Scal żądania scalenia projektu |
| [x gl repo mr rm](#x-gl-repo-mr-rm) | Usuń żądania scalenia projektu |
| [x gl repo mr info](#x-gl-repo-mr-info) | Pobierz informacje o żądaniach scalenia projektu |


### x gl repo mr ls

Lista żądań scalenia projektu


- **Użycie**:

```sh
x gl repo mr|pr ls
```

### x gl repo mr create

Utwórz żądania scalenia projektu


- **Przykłady**:

W repozytorium &lt;owner/repo&gt; utwórz żądanie scalenia o tytule &lt;title&gt; z gałęzi &lt;source_branch&gt; do gałęzi &lt;target_branch&gt;

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **Użycie**:

```sh
x gl repo mr|pr create
```

### x gl repo mr edit

Edytuj żądania scalenia projektu


- **Przykłady**:

edytuj tytuł żądania scalenia o id 16533 w repozytorium &lt;owner/repo&gt;

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **Użycie**:

```sh
x gl repo mr|pr edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator żądania scalenia |


### x gl repo mr merge

Scal żądania scalenia projektu


- **Przykłady**:

scal żądanie scalenia o id 16533 w repozytorium &lt;owner/repo&gt;

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **Użycie**:

```sh
x gl repo mr|pr merge <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator żądania scalenia |


### x gl repo mr rm

Usuń żądania scalenia projektu


- **Przykłady**:

usuń żądanie scalenia o id 16533 w repozytorium &lt;owner/repo&gt;

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **Użycie**:

```sh
x gl repo mr|pr rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator żądania scalenia |


### x gl repo mr info

Pobierz informacje o żądaniach scalenia projektu


- **Przykłady**:

pobierz informacje o żądaniu scalenia o id 16533 w repozytorium &lt;owner/repo&gt;

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **Użycie**:

```sh
x gl repo mr|pr info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator żądania scalenia |
