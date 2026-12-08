---
url: /pl/mod/gh/repo-tag.md
---
# x gh repo tag

zarządzanie tagami repozytorium

## Przykłady

Tworzy tag v0.0.1 dla &lt;commit_sha&gt; zdalnego repozytorium &lt;owner/repo&gt;

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo tag ls](#x-gh-repo-tag-ls) | wypisz listę tagów repozytorium |
| [x gh repo tag info](#x-gh-repo-tag-info) | pokaż szczegóły tagu |
| [x gh repo tag ref](#x-gh-repo-tag-ref) | pokaż informacje o referencji tagu |
| [x gh repo tag create](#x-gh-repo-tag-create) | utwórz tag repozytorium |
| [x gh repo tag rm](#x-gh-repo-tag-rm) | usuń tag repozytorium |


### x gh repo tag ls

wypisz listę tagów repozytorium


- **Użycie**:

```sh
x gh repo tag ls
```

### x gh repo tag info

pokaż szczegóły tagu


- **Użycie**:

```sh
x gh repo tag info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa tagu, np. (v0.0.1), lub .sha=&lt;tag_sha&gt; |


### x gh repo tag ref

pokaż informacje o referencji tagu


- **Użycie**:

```sh
x gh repo tag ref <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa tagu, np. (v0.0.1) |


### x gh repo tag create

utwórz tag repozytorium



::: tip
`--object` jest zwykle tworzony z ostatniego commita wskazanej gałęzi, a &lt;commit_sha&gt; gałęzi można uzyskać przez `x gh repo branch ...`
:::


- **Przykłady**:

Tworzy tag v0.0.1 na podstawie &lt;commit_sha&gt; zdalnego repozytorium &lt;owner/repo&gt;

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

- **Użycie**:

```sh
x gh repo tag create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa tagu, np. (v0.0.1) |


### x gh repo tag rm

usuń tag repozytorium


- **Użycie**:

```sh
x gh repo tag rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa tagu, np. (v0.0.1) |
