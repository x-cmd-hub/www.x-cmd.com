---
url: /de/mod/gt/repo-tag.md
---
# x gt repo tag

Repository-Tag-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo tag ls](#x-gt-repo-tag-ls) | Repository-Tags auflisten |
| [x gt repo tag create](#x-gt-repo-tag-create) | Repository-Tag erstellen |


### x gt repo tag ls

Repository-Tags auflisten


- **Verwendung**:

```sh
x gt repo tag ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |
| `--csv` | csv-Daten ausgeben |
| `--yml` | yml-Daten ausgeben |


### x gt repo tag create

Repository-Tag erstellen


- **Verwendung**:

```sh
x gt repo tag create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des zu erstellenden Tags |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--refs` &lt;branch_name&gt; | Name des Startbranches |
| `--message` &lt;tag_msg&gt; | Tag-Nachricht |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |
