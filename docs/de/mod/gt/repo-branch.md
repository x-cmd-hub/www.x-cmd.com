---
url: /de/mod/gt/repo-branch.md
---
# x gt repo branch

Repository-Branch-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo branch ls](#x-gt-repo-branch-ls) | Repository-Branches auflisten |
| [x gt repo branch info](#x-gt-repo-branch-info) | Detailinformationen zum Branch anzeigen |
| [x gt repo branch create](#x-gt-repo-branch-create) | Repository-Branch erstellen |
| [x gt repo branch default](#x-gt-repo-branch-default) | Standardbranch des Repositorys festlegen |
| [x gt repo branch protection](#x-gt-repo-branch-protection) | Verwaltung geschützter Branches |


### x gt repo branch ls

Repository-Branches auflisten


- **Verwendung**:

```sh
x gt repo branch ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | rohe JSON-Daten ausgeben |
| `--csv` | csv-Daten ausgeben |
| `--yml` | yml-Daten ausgeben |


### x gt repo branch info

Detailinformationen zum Branch anzeigen


- **Verwendung**:

```sh
x gt repo branch info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo branch create

Repository-Branch erstellen


- **Verwendung**:

```sh
x gt repo branch create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--refs` &lt;branch&gt; | Name des Ausgangsbranches |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo branch default

Standardbranch des Repositorys festlegen


- **Verwendung**:

```sh
x gt repo branch default [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo branch protection

Verwaltung geschützter Branches


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt repo branch protection set](#x-gt-repo-branch-protection-set) | Strategie für geschützte Branches festlegen |
| [x gt repo branch protection edit](#x-gt-repo-branch-protection-edit) | Strategie für geschützte Branches bearbeiten |
| [x gt repo branch protection unset](#x-gt-repo-branch-protection-unset) | Strategie für geschützte Branches entfernen |


### x gt repo branch protection set

Strategie für geschützte Branches festlegen


- **Verwendung**:

```sh
x gt repo branch protection set [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo branch protection edit

Strategie für geschützte Branches bearbeiten


- **Verwendung**:

```sh
x gt repo branch protection edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Zielbranches oder Platzhalter |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--pusher` &lt;admin&#124;none&#124;username(separator ;)&gt; | Liste der zum Pushen berechtigten Namen |
| `--merger` &lt;admin&#124;none&#124;username(separator ;)&gt; | Liste der zum Merge berechtigten Namen |
| `--new_wildcard` &lt;wildcard&gt; | neues Platzhalterzeichen aktualisieren |


### x gt repo branch protection unset

Strategie für geschützte Branches entfernen


- **Verwendung**:

```sh
x gt repo branch protection unset [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Zielbranches oder Platzhalter |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
