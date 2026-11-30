---
url: /de/mod/gl/repo-label.md
---
# x gl repo label

Verwaltung der Repo-Labels

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl repo label ls](#x-gl-repo-label-ls) | Repo-Labels auflisten |
| [x gl repo label create](#x-gl-repo-label-create) | Repo-Label erstellen |
| [x gl repo label get](#x-gl-repo-label-get) | Ein einzelnes Label abrufen |
| [x gl repo label rm](#x-gl-repo-label-rm) | Ein Label löschen |


### x gl repo label ls

Repo-Labels auflisten


- **Verwendung**:

```sh
x gl repo label ls [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--with_counts` |  | Ob die Anzahl der Issues und Merge-Requests einbezogen werden soll |
| `--include_ancestor_groups` |  | Liste der Labels zurückgeben, die den Suchkriterien entsprechen |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--search` | Schlüsselwort, nach dem gefiltert wird |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo label create

Repo-Label erstellen


- **Verwendung**:

```sh
x gl repo label create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name eines Labels |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--color` | Die Farbe des Labels in 6-stelliger Hex-Notation mit führendem #-Zeichen |
| `--description` | Die Beschreibung des Labels |
| `--priority` | Die Priorität des Labels. Muss größer oder gleich null sein, oder null, um die Priorität zu entfernen |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo label get

Ein einzelnes Label abrufen


- **Verwendung**:

```sh
x gl repo label get [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--include_ancestor_groups` |  | Liste der Labels zurückgeben, die den Suchkriterien entsprechen |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--label_id` | Die ID oder der Titel eines Labels des Projekts |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo label rm

Ein Label löschen


- **Verwendung**:

```sh
x gl repo label rm [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--label_id` | Die ID oder der Titel eines Labels des Projekts |
| `--yes`, `-y` | Abfrage vor dem Entfernen ignorieren |
