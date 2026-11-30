---
url: /de/mod/gl/repo.md
---
# x gl repo

Repository-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl repo ls](#x-gl-repo-ls) | Repos des Eigentümers auflisten |
| [x gl repo export](#x-gl-repo-export) | CSV-Daten des Repos exportieren |
| [x gl repo create](#x-gl-repo-create) | Repo erstellen |
| [x gl repo edit](#x-gl-repo-edit) | Repo-Konfiguration einrichten |
| [x gl repo cl](#x-gl-repo-cl) | Repo von Gitlab klonen |
| [x gl repo member](/de/mod/gl/repo-member.md) | Verwaltung der Repo-Mitglieder |
| [x gl repo release](/de/mod/gl/repo-release.md) | Verwaltung der Repo-Freigaben |
| [x gl repo mr](/de/mod/gl/repo-mr.md) | Verwaltung der Repo-Merge-Requests |
| [x gl repo hook](/de/mod/gl/repo-hook.md) | Verwaltung der Repo-Hooks |
| [x gl repo rename](#x-gl-repo-rename) | Repo umbenennen |
| [x gl repo apply](#x-gl-repo-apply) | Repo über die Konfigurationsdeklaration verwalten |
| [x gl repo branch](/de/mod/gl/repo-branch.md) | Verwaltung der Repo-Branches |
| [x gl repo info](#x-gl-repo-info) | Detaillierte Informationen zum Repo anzeigen |
| [x gl repo rm](#x-gl-repo-rm) | Repo entfernen |
| [x gl repo tag](/de/mod/gl/repo-tag.md) | Verwaltung der Repo-Tags |
| [x gl repo label](/de/mod/gl/repo-label.md) | Verwaltung der Repo-Labels |


### x gl repo ls

Repos des Eigentümers auflisten


- **Verwendung**:

```sh
x gl repo ls [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eigentümerpfad (Standard ist der aktuelle Benutzer) |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--visibility` |  | Sichtbarkeit des Repos |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--owned` | Vom Benutzer besessen |
| `--page` | Zielseite |
| `--per_page` | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo export

CSV-Daten des Repos exportieren


- **Verwendung**:

```sh
x gl repo export [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzerpfad (Standard ist der authentifizierte Benutzer) |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--visibility` |  | Sichtbarkeit des Repos |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--owned` | Benutzereigen |


### x gl repo create

Repo erstellen


- **Beispiele**:

ein öffentliches &lt;repo_name&gt;-Repo für den aktuellen Benutzer erstellen

```sh
x gl repo create --visibility public <repo_name>
```

ein &lt;repo_name&gt;-Repo für die Gruppe &lt;group_path&gt; erstellen

```sh
x gl repo create --group <group_path> <repo_name>
```

ein &lt;repo_name&gt;-Repo für die Gruppe &lt;group_path&gt; erstellen

```sh
x gl repo create <group_path>/<repo_name>
```

- **Verwendung**:

```sh
x gl repo create [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repo-Name |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--visibility` &lt;level&gt; |  | Sichtbarkeitsstufe des Repos ansehen |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-p`, `--path` &lt;path&gt; | Repo-Pfad |
| `--group`, `-g` &lt;group_path&#124;.id=group_id&gt; | Namespace für das neue Repo oder .id=Namespace-ID |
| `--default_branch` &lt;branch&gt; | Standard-Branch des Projekts |
| `--tag_list` &lt;tag1,tag2&gt; | Die Liste der Tags eines Projekts |
| `--description` &lt;str&gt; | Beschreibung des Projekts |
| `--ci_config_path` &lt;path&gt; | Der Pfad zur CI-Konfigurationsdatei |
| `--initialize_with_readme` &lt;path&gt; | Ob ein Git-Repository mit nur einer README.md-Datei erstellt werden soll |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo edit

Repo-Konfiguration einrichten


- **Verwendung**:

```sh
x gl repo edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--visibility` |  | Sichtbarkeitsstufe des Repos ansehen |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--tag_list` &lt;tag1,tag2&gt; | Die Liste der Tags eines Repos |
| `--description` | Kurze Repo-Beschreibung |
| `--default_branch` | Der Name des Standard-Branches |
| `--name` | Der Name des Repos |
| `-p`, `--path` | Benutzerdefinierter Repository-Name für das Repo |
| `-ci_config_path` | Der Pfad zur CI-Konfigurationsdatei |
| `--yes`, `-y` | Abfrage vor dem Entfernen ignorieren |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo cl

Repo von Gitlab klonen


- **Verwendung**:

```sh
x gl repo cl|clone <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;repoPath&gt; (Standard ownerPath: aktueller Benutzer) |
| `#2` | Verzeichnis |


### x gl repo rename

Repo umbenennen


- **Verwendung**:

```sh
x gl repo rename [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Neuer Repo-Name |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | Abfrage vor dem Umbenennen ignorieren |


### x gl repo apply

Repo über die Konfigurationsdeklaration verwalten


- **Verwendung**:

```sh
x gl repo apply
```

### x gl repo info

Detaillierte Informationen zum Repo anzeigen


- **Verwendung**:

```sh
x gl repo info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--license` | Projektlizenzdaten einbeziehen |
| `--statistics` | Projektstatistiken einbeziehen. Nur für Mitglieder mit der Rolle Reporter oder höher verfügbar |
| `--with_custom_attributes` | Benutzerdefinierte Attribute in die Antwort aufnehmen. (nur Administratoren) |


### x gl repo rm

Repo entfernen


- **Verwendung**:

```sh
x gl repo rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yes`, `-y` | Abfrage vor dem Entfernen ignorieren |
