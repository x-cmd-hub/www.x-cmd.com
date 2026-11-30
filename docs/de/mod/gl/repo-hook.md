---
url: /de/mod/gl/repo-hook.md
---
# x gl repo hook

Verwaltung der Repo-Hooks

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl repo hook ls](#x-gl-repo-hook-ls) | Repo-Hooks auflisten |
| [x gl repo hook info](#x-gl-repo-hook-info) | Repo-Hook-Informationen ausgeben |
| [x gl repo hook create](#x-gl-repo-hook-create) | Repo-Hook erstellen |
| [x gl repo hook edit](#x-gl-repo-hook-edit) | Repo-Hook bearbeiten |
| [x gl repo hook rm](#x-gl-repo-hook-rm) | Repo-Hook entfernen |


### x gl repo hook ls

Repo-Hooks auflisten


- **Verwendung**:

```sh
x gl repo hook ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo hook info

Repo-Hook-Informationen ausgeben


- **Beispiele**:

Die Hook-Informationen mit der ID 16533 im &lt;owner/repo&gt;-Repo abrufen

```sh
x gl repo hook info --repo <owner/repo> 16533
```

- **Verwendung**:

```sh
x gl repo hook info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die eindeutige Kennung des Hooks |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo hook create

Repo-Hook erstellen


- **Beispiele**:

Einen Hook mit der URL &lt;url&gt; für das &lt;owner/repo&gt;-Repo hinzufügen

```sh
x gl repo hook create --repo <owner/repo> --url <url>
```

- **Verwendung**:

```sh
x gl repo hook create [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--url` | Die Hook-URL |
| `--token` | Geheimes Token zur Validierung empfangener Nutzlasten |
| `--push_events_branch_filter` | Hook nur bei Push-Ereignissen für übereinstimmende Branches auslösen |
| `--issues_events` | Hook bei Issue-Ereignissen auslösen |
| `--job_events` | Hook bei Job-Ereignissen auslösen |
| `--note_events` | Hook bei Notiz-Ereignissen auslösen |
| `--push_events` | Hook bei Push-Ereignissen auslösen |
| `--pipeline_events` | Hook bei Pipeline-Ereignissen auslösen |
| `--tag_push_events` | Hook bei Tag-Push-Ereignissen auslösen |
| `--wiki_page_events` | Hook bei Wiki-Ereignissen auslösen |
| `--deployment_events` | Hook bei Wiki-Ereignissen auslösen |
| `--merge_requests_events` | Hook bei Wiki-Ereignissen auslösen |
| `--enable_ssl_verification` | SSL-Überprüfung beim Auslösen des Hooks durchführen |
| `--confidential_note_events` | Hook bei vertraulichen Notiz-Ereignissen auslösen |
| `--confidential_issues_events` | Hook bei vertraulichen Issue-Ereignissen auslösen |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo hook edit

Repo-Hook bearbeiten


- **Beispiele**:

Die URL des Hooks mit der ID 16533 im &lt;owner/repo&gt;-Repo bearbeiten

```sh
x gl repo hook edit --repo <owner/repo> --url <url> 16533
```

- **Verwendung**:

```sh
x gl repo hook edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die eindeutige Kennung des Hooks |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--url` | Die Hook-URL |
| `--token` | Geheimes Token zur Validierung empfangener Nutzlasten |
| `--push_events_branch_filter` | Hook nur bei Push-Ereignissen für übereinstimmende Branches auslösen |
| `--issues_events` | Hook bei Issue-Ereignissen auslösen |
| `--job_events` | Hook bei Job-Ereignissen auslösen |
| `--note_events` | Hook bei Notiz-Ereignissen auslösen |
| `--push_events` | Hook bei Push-Ereignissen auslösen |
| `--pipeline_events` | Hook bei Pipeline-Ereignissen auslösen |
| `--releases_events` | Hook bei Freigabe-Ereignissen auslösen |
| `--tag_push_events` | Hook bei Tag-Push-Ereignissen auslösen |
| `--wiki_events` | Hook bei Wiki-Ereignissen auslösen |
| `--deployment_events` | Hook bei Wiki-Ereignissen auslösen |
| `--merge_requests_events` | Hook bei Wiki-Ereignissen auslösen |
| `--enable_ssl_verification` | SSL-Überprüfung beim Auslösen des Hooks durchführen |
| `--confidential_note_events` | Hook bei vertraulichen Notiz-Ereignissen auslösen |
| `--confidential_issues_events` | Hook bei vertraulichen Issue-Ereignissen auslösen |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo hook rm

Repo-Hook entfernen


- **Beispiele**:

Den Merge-Request mit der ID 16533 im &lt;owner/repo&gt;-Repo entfernen

```sh
x gl repo hook rm --repo <owner/repo> 16533
```

- **Verwendung**:

```sh
x gl repo hook rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die eindeutige Kennung des Hooks |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Abfrage vor dem Entfernen ignorieren |
