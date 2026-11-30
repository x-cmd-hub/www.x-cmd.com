---
url: /de/mod/gl/repo-release.md
---
# x gl repo release

Verwaltung der Repo-Freigaben

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl repo release ls](#x-gl-repo-release-ls) | Repo-Freigaben auflisten |
| [x gl repo release create](#x-gl-repo-release-create) | Repo-Freigabe erstellen |
| [x gl repo release info](#x-gl-repo-release-info) | Detaillierte Informationen zum Repo anzeigen |
| [x gl repo release edit](#x-gl-repo-release-edit) | Freigabeinformationen bearbeiten |
| [x gl repo release rm](#x-gl-repo-release-rm) | Repo-Freigabe entfernen |
| [x gl repo release attachment](#x-gl-repo-release-attachment) | Verwaltung der Freigabe-Anhänge |


### x gl repo release ls

Repo-Freigaben auflisten


- **Verwendung**:

```sh
x gl repo release ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo release create

Repo-Freigabe erstellen


- **Beispiele**:

Das Tag, aus dem die &lt;owner/repo&gt;-Freigabe v1.0.0 erstellt wird

```sh
x gl repo release create --repo <owner/repo> v1.0.0
```

- **Verwendung**:

```sh
x gl repo release create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Das Tag, aus dem die Freigabe erstellt wird |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--ref` | Es kann ein Commit-SHA, ein anderer Tag-Name oder ein Branch-Name sein |
| `--name` &lt;relese_name&gt; | Der Name der Freigabe (Standard tag_name) |
| `--description` &lt;relese_desc(support markdown)&gt; | Die Beschreibung der Freigabe |
| `--milestones` &lt;str&gt; | Der Titel jedes Meilenstein, mit dem die Freigabe verknüpft ist |
| `--assets_links` &lt;JSON str (stdin -)&gt; | Ein JSON-Objekt mit Links auf vordefinierte Assets. |
| `--released_at` &lt;ISO 8601&gt; | Das Datum, an dem die Freigabe bereit ist/war (Standard: aktuelle Zeit) |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo release info

Detaillierte Informationen zum Repo anzeigen


- **Verwendung**:

```sh
x gl repo release info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Das Git-Tag, mit dem die Freigabe verknüpft ist |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--include_html_description` | Wenn wahr, enthält die Antwort HTML-gerendertes Markdown der Freigabebeschreibung |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo release edit

Freigabeinformationen bearbeiten


- **Verwendung**:

```sh
x gl repo release edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Das Git-Tag, mit dem die Freigabe verknüpft ist |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--name` | Der Name der Freigabe |
| `--description` | Die Beschreibung der Freigabe. Sie können Markdown verwenden |
| `--milestones` | Der Titel jedes Meilenstein, der mit der Freigabe verknüpft werden soll |
| `--released_at` | Das Datum, an dem die Freigabe bereit ist/war |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo release rm

Repo-Freigabe entfernen


- **Verwendung**:

```sh
x gl repo release rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Das Git-Tag, mit dem die Freigabe verknüpft ist |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Abfrage vor dem Entfernen ignorieren |


### x gl repo release attachment

Verwaltung der Freigabe-Anhänge


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gl repo release attachment ls](#x-gl-repo-release-attachment-ls) | Links zu Repo-Freigabe-Anhängen auflisten |
| [x gl repo release attachment info](#x-gl-repo-release-attachment-info) | Detaillierte Informationen zum Freigabe-Anhang anzeigen |
| [x gl repo release attachment create](#x-gl-repo-release-attachment-create) | Repo-Freigabe-Link erstellen |
| [x gl repo release attachment edit](#x-gl-repo-release-attachment-edit) | Informationen des Repo-Freigabe-Anhanglinks bearbeiten |
| [x gl repo release attachment rm](#x-gl-repo-release-attachment-rm) | Repo-Freigabe-Anhanglink entfernen |
| [x gl repo release attachment upload](#x-gl-repo-release-attachment-upload) | Datei als Asset hochladen und Release-Asset-Link erstellen |


### x gl repo release attachment ls

Links zu Repo-Freigabe-Anhängen auflisten


- **Verwendung**:

```sh
x gl repo release attachment|asset ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--tag_name` | Das Git-Tag, mit dem die Freigabe verknüpft ist |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo release attachment info

Detaillierte Informationen zum Freigabe-Anhang anzeigen


- **Verwendung**:

```sh
x gl repo release attachment|asset info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die ID des Links |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--tag_name` | Das Git-Tag, mit dem die Freigabe verknüpft ist |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo release attachment create

Repo-Freigabe-Link erstellen


- **Verwendung**:

```sh
x gl repo release attachment|asset create [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--tag_name` | Das Git-Tag, mit dem die Freigabe verknüpft ist |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--name` | Der Name des Links. Linknamen müssen innerhalb der Freigabe eindeutig sein |
| `--url` | Die URL des Links |
| `--filepath` | Optionaler Pfad für einen direkten Asset-Link |
| `--link_type` | Der Typ des Links |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo release attachment edit

Informationen des Repo-Freigabe-Anhanglinks bearbeiten


- **Verwendung**:

```sh
x gl repo release attachment|asset edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die ID des Links |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--tag_name` | Das Git-Tag, mit dem die Freigabe verknüpft ist |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--name` | Der Name des Links. Linknamen müssen innerhalb der Freigabe eindeutig sein |
| `--url` | Die URL des Links |
| `--filepath` | Optionaler Pfad für einen direkten Asset-Link |
| `--link_type` | Der Typ des Links |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo release attachment rm

Repo-Freigabe-Anhanglink entfernen


- **Verwendung**:

```sh
x gl repo release attachment|asset rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die ID des Links |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--tag_name` | Das Git-Tag, mit dem die Freigabe verknüpft ist |
| `--yes`, `-y` | Abfrage vor dem Entfernen ignorieren |


### x gl repo release attachment upload

Datei als Asset hochladen und Release-Asset-Link erstellen


- **Beispiele**:

Die Datei &lt;file_path&gt; als Anhang zum Release-Tag &lt;tag&gt; des &lt;owner/repo&gt;-Repos hochladen

```sh
x gl repo release attachment upload --repo|-r <owner/repo> --tag_name <tag> <file_path>
```

- **Verwendung**:

```sh
x gl repo release attachment|asset upload [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zielpfad der hochzuladenen Anhangdatei (stdin -) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--tag_name` &lt;tag&gt; | Das Git-Tag, mit dem die Freigabe verknüpft ist |
| `--name` &lt;link_name&gt; | Der Name des Anhanglinks (Standard: Dateiname) |
| `--filepath` &lt;path&gt; | Optionaler Pfad für einen direkten Asset-Link. (Standard: /filename) |
| `--link_type` &lt;type&gt; | Der Typ des Links |
