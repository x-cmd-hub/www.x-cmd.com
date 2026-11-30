---
url: /de/mod/gl/repo-branch.md
---
# x gl repo branch

Verwaltung der Repo-Branches

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl repo branch ls](#x-gl-repo-branch-ls) | Repo-Branches auflisten |
| [x gl repo branch info](#x-gl-repo-branch-info) | Info zum Repo-Branch abrufen |
| [x gl repo branch rm](#x-gl-repo-branch-rm) | Repo-Branch löschen |
| [x gl repo branch default](#x-gl-repo-branch-default) | Standard-Branch festlegen |
| [x gl repo branch protection](#x-gl-repo-branch-protection) | Verwaltung geschützter Branches |


### x gl repo branch ls

Repo-Branches auflisten


- **Verwendung**:

```sh
x gl repo branch ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--search` &lt;owner/repo&gt; | Liste der Branches zurückgeben, die die Suchzeichenkette enthalten |
| `--page` | Zielseite |
| `--per_page` | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo branch info

Info zum Repo-Branch abrufen


- **Verwendung**:

```sh
x gl repo branch info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo branch rm

Repo-Branch löschen


- **Verwendung**:

```sh
x gl repo branch rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--merged` | Alle Branches löschen, die in den Standard-Branch des Repos gemerged wurden |


### x gl repo branch default

Standard-Branch festlegen


- **Verwendung**:

```sh
x gl repo branch default [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo branch protection

Verwaltung geschützter Branches


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gl repo branch protection info](#x-gl-repo-branch-protection-info) | Info zum geschützten Branch |
| [x gl repo branch protection ls](#x-gl-repo-branch-protection-ls) | Liste geschützter Branches |
| [x gl repo branch protection unset](#x-gl-repo-branch-protection-unset) | Branch-Schutz entfernen |
| [x gl repo branch protection set](#x-gl-repo-branch-protection-set) | Branch als geschützten Branch festlegen |


### x gl repo branch protection info

Info zum geschützten Branch


- **Verwendung**:

```sh
x gl repo branch protection info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo branch protection ls

Liste geschützter Branches


- **Verwendung**:

```sh
x gl repo branch protection ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--search` | Name oder Teil des Namens der gesuchten geschützten Branches |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo branch protection unset

Branch-Schutz entfernen


- **Verwendung**:

```sh
x gl repo branch protection unset [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |


### x gl repo branch protection set

Branch als geschützten Branch festlegen


- **Verwendung**:

```sh
x gl repo branch protection set [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--push_access_level` | Zum Pushen erlaubte Zugriffsstufen (Standard: 40) |
| `--merge_access_level` | Zum Mergen erlaubte Zugriffsstufen (Standard: 40) |
| `--unprotect_access_level` | Zum Aufheben des Schutzes erlaubte Zugriffsstufen (Standard: 40) |
| `--allow_force_push` | Allen Benutzern mit Push-Zugriff erlauben, Force-Push zu verwenden |
| `--json`, `-j` | Rohdaten als JSON ausgeben |
