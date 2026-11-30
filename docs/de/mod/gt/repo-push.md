---
url: /de/mod/gt/repo-push.md
---
# x gt repo push

Repository-Push-Regel-Verwaltung

## Beispiele

Push-Regel einrichten und aktivieren, die nur E-Mail-Suffixe '@x-cmd.com' erlaubt

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo push set](#x-gt-repo-push-set) | Repository-Push-Regel konfigurieren |
| [x gt repo push info](#x-gt-repo-push-info) | Informationen zur Repository-Push-Regel abrufen |


### x gt repo push set

Repository-Push-Regel konfigurieren


- **Beispiele**:

Push-Regel einrichten und aktivieren, die nur E-Mail-Suffixe '@x-cmd.com' erlaubt

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

- **Verwendung**:

```sh
x gt repo push set [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--author_email_suffix` &lt;email_suffix&gt; | Push-E-Mail-Suffix festlegen |
| `--commit_message_regex` &lt;regex&gt; | Commit-Nachrichten-Regex festlegen |
| `--max_file_size` &lt;size&gt; | Einzelne Dateigröße begrenzen (MB, &lt;=100MB) |
| `--restrict_push_own_commit` | Nur eigene Commits mit der E-Mail des Eigentümers pushen |
| `--restrict_author_email_suffix` | Nur Push mit bestimmtem E-Mail-Suffix aktivieren |
| `--restrict_commit_message` | Commit-Nachrichten-Regex-Prüfung aktivieren |
| `--restrict_file_size` | Prüfung der einzelnen Dateigröße aktivieren |
| `--except_manager` | Repo-Admin von allen Prüfungen ausnehmen aktivieren |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo push info

Informationen zur Repository-Push-Regel abrufen


- **Verwendung**:

```sh
x gt repo push info [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |
