---
url: /de/mod/gh/repo-branch.md
---
# x gh repo branch

Verwaltung der Repo-Branches

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo branch ls](#x-gh-repo-branch-ls) | Interaktive UI zeigt Repo-Branches |
| [x gh repo branch ll](#x-gh-repo-branch-ll) | Liste der Repo-Branches auflisten |
| [x gh repo branch info](#x-gh-repo-branch-info) | Detailinformationen zum Branch anzeigen |
| [x gh repo branch ref](#x-gh-repo-branch-ref) | Referenzinformationen des Branchs anzeigen |
| [x gh repo branch create](#x-gh-repo-branch-create) | Repo-Branch erstellen |
| [x gh repo branch default](#x-gh-repo-branch-default) | Standard-Branch des Repos einrichten |
| [x gh repo branch rename](#x-gh-repo-branch-rename) | Repo-Branch umbenennen |
| [x gh repo branch rm](#x-gh-repo-branch-rm) | Repo-Branch entfernen |
| [x gh repo branch protection](#x-gh-repo-branch-protection) | Verwaltung der Repo-Schutz-Branches |


### x gh repo branch ls

Interaktive UI zeigt Repo-Branches


- **Beispiele**:

Mit interaktiver UI alle Branches des Repos x-cmd/x-cmd auflisten

```sh
x gh repo branch ls -r x-cmd/x-cmd
```

Mit interaktiver UI alle geschützten Branches des Repos x-cmd/x-cmd auflisten

```sh
x gh repo branch ls --protected --repo x-cmd/x-cmd
```

- **Verwendung**:

```sh
x gh repo branch ls
```

### x gh repo branch ll

Liste der Repo-Branches auflisten


- **Beispiele**:

Alle Branches des Repos x-cmd/x-cmd mit Terminaltabelle auflisten

```sh
x gh repo branch ll -r x-cmd/x-cmd
```

Alle geschützten Branches des Repos x-cmd/x-cmd mit Terminaltabelle auflisten

```sh
x gh repo branch ll --protected --repo x-cmd/x-cmd
```

- **Verwendung**:

```sh
x gh repo branch ll
```

### x gh repo branch info

Detailinformationen zum Branch anzeigen


- **Beispiele**:

Details des main-Branches im Repo x-cmd/x-cmd auflisten

```sh
x gh repo branch info --repo x-cmd/x-cmd main
```

- **Verwendung**:

```sh
x gh repo branch info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Branchs |


### x gh repo branch ref

Referenzinformationen des Branchs anzeigen


- **Beispiele**:

Referenzinformationen des main-Branches von x-cmd/x-cmd anzeigen

```sh
x gh repo branch ref -r x-cmd/x-cmd main
```

- **Verwendung**:

```sh
x gh repo branch ref <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Branchs |


### x gh repo branch create

Repo-Branch erstellen


- **Verwendung**:

```sh
x gh repo branch create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Branchs |


### x gh repo branch default

Standard-Branch des Repos einrichten


- **Verwendung**:

```sh
x gh repo branch default <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Branchs |


### x gh repo branch rename

Repo-Branch umbenennen


- **Verwendung**:

```sh
x gh repo branch rename <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | neuer Name des Branchs |


### x gh repo branch rm

Repo-Branch entfernen


- **Verwendung**:

```sh
x gh repo branch rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Branchs |


### x gh repo branch protection

Verwaltung der Repo-Schutz-Branches


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gh repo branch protection ls](#x-gh-repo-branch-protection-ls) | Liste der Schutz-Branches |
| [x gh repo branch protection info](#x-gh-repo-branch-protection-info) | Informationen zum Schutz-Branch |
| [x gh repo branch protection set](#x-gh-repo-branch-protection-set) | Repo-Schutz-Branch einrichten |
| [x gh repo branch protection unset](#x-gh-repo-branch-protection-unset) | Schutz-Branch-Strategie des Repos entfernen |


### x gh repo branch protection ls

Liste der Schutz-Branches


- **Verwendung**:

```sh
x gh repo branch protection ls
```

### x gh repo branch protection info

Informationen zum Schutz-Branch


- **Verwendung**:

```sh
x gh repo branch protection info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Branchs |


### x gh repo branch protection set

Repo-Schutz-Branch einrichten


- **Verwendung**:

```sh
x gh repo branch protection set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Branchs |


### x gh repo branch protection unset

Schutz-Branch-Strategie des Repos entfernen


- **Verwendung**:

```sh
x gh repo branch protection unset <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Branchs |
