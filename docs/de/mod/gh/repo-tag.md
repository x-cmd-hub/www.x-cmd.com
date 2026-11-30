---
url: /de/mod/gh/repo-tag.md
---
# x gh repo tag

Verwaltung der Repo-Tags

## Beispiele

Erstellt ein v0.0.1-Tag für den &lt;commit_sha&gt; des Remote-Repos &lt;owner/repo&gt;

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo tag ls](#x-gh-repo-tag-ls) | Liste der Repo-Tags auflisten |
| [x gh repo tag info](#x-gh-repo-tag-info) | Detailinformationen zum Tag anzeigen |
| [x gh repo tag ref](#x-gh-repo-tag-ref) | Referenzinformationen des Tags anzeigen |
| [x gh repo tag create](#x-gh-repo-tag-create) | Repo-Tag erstellen |
| [x gh repo tag rm](#x-gh-repo-tag-rm) | Repo-Tag entfernen |


### x gh repo tag ls

Liste der Repo-Tags auflisten


- **Verwendung**:

```sh
x gh repo tag ls
```

### x gh repo tag info

Detailinformationen zum Tag anzeigen


- **Verwendung**:

```sh
x gh repo tag info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Tag-Name, z. B. (v0.0.1), oder .sha=&lt;tag_sha&gt; |


### x gh repo tag ref

Referenzinformationen des Tags anzeigen


- **Verwendung**:

```sh
x gh repo tag ref <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Tag-Name, z. B. (v0.0.1) |


### x gh repo tag create

Repo-Tag erstellen



::: tip
`--object` wird üblicherweise mit dem letzten Commit des angegebenen Branchs erstellt, und den &lt;commit_sha&gt; des Branchs erhältst du über `x gh repo branch ...`
:::


- **Beispiele**:

Erstellt ein v0.0.1-Tag basierend auf dem &lt;commit_sha&gt; des Remote-Repos &lt;owner/repo&gt;

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

- **Verwendung**:

```sh
x gh repo tag create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Tag-Name, z. B. (v0.0.1) |


### x gh repo tag rm

Repo-Tag entfernen


- **Verwendung**:

```sh
x gh repo tag rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Tag-Name, z. B. (v0.0.1) |
