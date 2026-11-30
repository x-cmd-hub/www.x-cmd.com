---
url: /de/mod/git/part.md
---
# x git part

Teil-Repository-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x git part cl](#x-git-part-cl) | Git-Repository dünn besetzen. Nur alle Dateien der obersten Ebene einschließen |
| [x git part ls](#x-git-part-ls) | Kurzalias für `git ls-tree`. Inhalt des Baumobjekts auflisten |
| [x git part set](#x-git-part-set) | Kurzalias für `x git part checkout set`. Dateien und Verzeichnisse für den partiellen Checkout angeben |
| [x git part add](#x-git-part-add) | Kurzalias für `x git part checkout add`. Datei oder Ordner für den partiellen Checkout hinzufügen |
| [x git part checkout](#x-git-part-checkout) | Teil-Checkout-Verwaltung. Wrapper für 'git sparse-checkout' |


### x git part cl

Git-Repository dünn besetzen. Nur alle Dateien der obersten Ebene einschließen


- **Verwendung**:

```sh
x git part cl|clone <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Remote-Repository-URL |


### x git part ls

Kurzalias für `git ls-tree`. Inhalt des Baumobjekts auflisten


- **Verwendung**:

```sh
x git part ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Referenz angeben. Standard ist HEAD |


### x git part set

Kurzalias für `x git part checkout set`. Dateien und Verzeichnisse für den partiellen Checkout angeben


- **Verwendung**:

```sh
x git part set <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Datei oder Verzeichnis |


### x git part add

Kurzalias für `x git part checkout add`. Datei oder Ordner für den partiellen Checkout hinzufügen


- **Verwendung**:

```sh
x git part add <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Datei oder Verzeichnis |


### x git part checkout

Teil-Checkout-Verwaltung. Wrapper für 'git sparse-checkout'


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x git part checkout init](#x-git-part-checkout-init) | Teil-Checkout initialisieren |
| [x git part checkout ls](#x-git-part-checkout-ls) | Dateien und Ordner des partiellen Checkouts auflisten |
| [x git part checkout set](#x-git-part-checkout-set) | Dateien und Verzeichnisse für den partiellen Checkout einrichten |
| [x git part checkout add](#x-git-part-checkout-add) | Datei oder Ordner für den partiellen Checkout hinzufügen |
| [x git part checkout disable](#x-git-part-checkout-disable) | Teil-Checkout-Modus deaktivieren. Zum vollständigen Repository-Modus zurückkehren |
| [x git part checkout reapply](#x-git-part-checkout-reapply) | Teil-Checkout-Modus erneut anwenden |


### x git part checkout init

Teil-Checkout initialisieren


- **Verwendung**:

```sh
x git part checkout|co init
```

### x git part checkout ls

Dateien und Ordner des partiellen Checkouts auflisten


- **Verwendung**:

```sh
x git part checkout|co ls
```

### x git part checkout set

Dateien und Verzeichnisse für den partiellen Checkout einrichten


- **Verwendung**:

```sh
x git part checkout|co set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name der Datei oder des Verzeichnisses. [ Standardmäßig alle Dateien und Verzeichnisse ] |


### x git part checkout add

Datei oder Ordner für den partiellen Checkout hinzufügen


- **Verwendung**:

```sh
x git part checkout|co add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Datei oder Verzeichnis |


### x git part checkout disable

Teil-Checkout-Modus deaktivieren. Zum vollständigen Repository-Modus zurückkehren


- **Verwendung**:

```sh
x git part checkout|co disable
```

### x git part checkout reapply

Teil-Checkout-Modus erneut anwenden


- **Verwendung**:

```sh
x git part checkout|co reapply
```