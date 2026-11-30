---
url: /de/mod/gl/repo-tag.md
---
# x gl repo tag

Verwaltung der Repo-Tags

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl repo tag ls](#x-gl-repo-tag-ls) | Repo-Tags auflisten |
| [x gl repo tag info](#x-gl-repo-tag-info) | Info zum Repo-Tag anzeigen |
| [x gl repo tag create](#x-gl-repo-tag-create) | Repo-Tag erstellen |
| [x gl repo tag rm](#x-gl-repo-tag-rm) | Repo-Tag entfernen |


### x gl repo tag ls

Repo-Tags auflisten


- **Verwendung**:

```sh
x gl repo tag ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--order_by` | Tags zurückgeben, sortiert nach Name oder Aktualisierungszeit. Standard ist updated |
| `--sort` | Tags in aufsteigender oder absteigender Reihenfolge zurückgeben. Standard ist desc |
| `--include_html_description` | Liste der Tags zurückgeben, die den Suchkriterien entsprechen |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo tag info

Info zum Repo-Tag anzeigen


- **Verwendung**:

```sh
x gl repo tag info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name des Tags |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo tag create

Repo-Tag erstellen


- **Verwendung**:

```sh
x gl repo tag create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name des Tags |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--ref` | Tag mit Commit-SHA, anderem Tag-Namen oder Branch-Namen erstellen |
| `--message` | Erstellt einen annotierten Tag |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo tag rm

Repo-Tag entfernen


- **Verwendung**:

```sh
x gl repo tag rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name des Tags |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Abfrage vor dem Entfernen ignorieren |
