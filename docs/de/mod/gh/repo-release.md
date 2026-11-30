---
url: /de/mod/gh/repo-release.md
---
# x gh repo release

Verwaltung der Repo-Releases

## Beispiele

Alle veröffentlichten Versionen des Repos x-cmd/x-cmd auflisten

```sh
x gh repo release ls -r x-cmd/x-cmd
```

Release für den v0.0.1-Tag erstellen

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Datei &lt;file_path&gt; als Release-Anhang &lt;releaese_id&gt; im Repo &lt;owner/repo&gt; hochladen

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo release ls](#x-gh-repo-release-ls) | Repository-Releases auflisten |
| [x gh repo release create](#x-gh-repo-release-create) | Repository-Release erstellen |
| [x gh repo release edit](#x-gh-repo-release-edit) | Release-Informationen aktualisieren |
| [x gh repo release info](#x-gh-repo-release-info) | Detaillierte Informationen zum Release anzeigen |
| [x gh repo release latest](#x-gh-repo-release-latest) | Neuestes Release anzeigen |
| [x gh repo release rm](#x-gh-repo-release-rm) | Repository-Release entfernen |
| [x gh repo release attachment](#x-gh-repo-release-attachment) | Verwaltung der Release-Anhänge |


### x gh repo release ls

Repository-Releases auflisten


- **Beispiele**:

Alle veröffentlichten Versionen des Repositorys x-cmd/x-cmd auflisten

```sh
x gh repo release ls -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x gh repo release ls
```

### x gh repo release create

Repository-Release erstellen


- **Beispiele**:

Release für den Tag v0.0.1 erstellen

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Release mit dem Namen v1.1.0 und der Beschreibung '# v1.1.0' auf dem main-Branch von x-cmd/x-cmd erstellen

```sh
x gh repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Verwendung**:

```sh
x gh repo release create
```

### x gh repo release edit

Release-Informationen aktualisieren


- **Beispiele**:

Das Release mit der ID &lt;release_id&gt; zur Vorabversion bearbeiten

```sh
x gh repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Verwendung**:

```sh
x gh repo release edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID (erhältlich über `x gh repo release ls`) |


### x gh repo release info

Detaillierte Informationen zum Release anzeigen


- **Beispiele**:

Informationen zum Release mit der ID &lt;release_id&gt; im Repository x-cmd/x-cmd anzeigen

```sh
x gh repo release info -r x-cmd/x-cmd <release_id>
```

- **Verwendung**:

```sh
x gh repo release info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID (mit `x gh repo release ls` abrufbar) |


### x gh repo release latest

Neuestes Release anzeigen


- **Beispiele**:

Neuestes Release des Repositorys x-cmd/x-cmd anzeigen

```sh
x gh repo release latest -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x gh repo release latest
```

### x gh repo release rm

Repository-Release entfernen


- **Beispiele**:

Das Release mit der ID &lt;release_id&gt; im Repository x-cmd/x-cmd entfernen

```sh
x gh repo release rm -r x-cmd/x-cmd <release_id>
```

- **Verwendung**:

```sh
x gh repo release rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID (mit `x gh repo release ls` abrufbar) |


### x gh repo release attachment

Verwaltung der Release-Anhänge


- **Beispiele**:

Alle Anhangsressourcen im Release mit der ID &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; auflisten

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Die Datei &lt;file_path&gt; als Anhang zum Release &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; hochladen

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Alle Anhänge aus dem Release mit der ID &lt;release_id&gt; im Repository &lt;owner/repo&gt; herunterladen

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gh repo release attachment ls](#x-gh-repo-release-attachment-ls) | Release-Anhänge auflisten |
| [x gh repo release attachment info](#x-gh-repo-release-attachment-info) | Informationen zu einem Release-Anhang abrufen |
| [x gh repo release attachment upload](#x-gh-repo-release-attachment-upload) | Release-Anhang hochladen |
| [x gh repo release attachment edit](#x-gh-repo-release-attachment-edit) | Informationen zum Release-Anhang bearbeiten |
| [x gh repo release attachment rm](#x-gh-repo-release-attachment-rm) | Release-Anhang löschen |
| [x gh repo release attachment download](#x-gh-repo-release-attachment-download) | Die angegebenen Release-Anhänge herunterladen |
| [x gh repo release attachment downloadall](#x-gh-repo-release-attachment-downloadall) | Alle Anhänge des angegebenen Releases herunterladen |


### x gh repo release attachment ls

Release-Anhänge auflisten


- **Beispiele**:

Alle Anhangsressourcen im Release mit der ID &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; auflisten

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Verwendung**:

```sh
x gh repo release attachment|asset ls
```

### x gh repo release attachment info

Informationen zu einem Release-Anhang abrufen


- **Beispiele**:

Informationen zum Anhang mit der ID &lt;attachment_id&gt; im Repository &lt;owner/repo&gt; anzeigen

```sh
x gh repo release attachment info --repo <owner/repo> <attachment_id>
```

- **Verwendung**:

```sh
x gh repo release attachment|asset info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID (mit `x gh repo release attachment ls` abrufbar) |


### x gh repo release attachment upload

Release-Anhang hochladen


- **Beispiele**:

Die Datei &lt;file_path&gt; als Anhang zum Release &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; hochladen

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Verwendung**:

```sh
x gh repo release attachment|asset upload <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der hochgeladenen Anhangsdatei, stdin '-' |


### x gh repo release attachment edit

Informationen zum Release-Anhang bearbeiten


- **Beispiele**:

Die Anhänge im Repository &lt;owner/repo&gt; umbenennen

```sh
x gh repo release attachment edit --repo <owner/repo> --name <file_name> <attachment_id>
```

- **Verwendung**:

```sh
x gh repo release attachment|asset edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID (über `x gh repo release attachment ls` abrufbar) |


### x gh repo release attachment rm

Release-Anhang löschen


- **Beispiele**:

Die Anhangsressource mit der ID &lt;attachment_id&gt; im Repository &lt;owner/repo&gt; entfernen

```sh
x gh repo release attachment rm --repo <owner/repo> <attachment_id>
```

- **Verwendung**:

```sh
x gh repo release attachment|asset rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID (mit `x gh repo release attachment ls` abrufbar) |


### x gh repo release attachment download

Die angegebenen Release-Anhänge herunterladen


- **Beispiele**:

Die Anhangsressource mit der ID &lt;attachment_id&gt; im Repository &lt;owner/repo&gt; herunterladen

```sh
x gh repo release attachment download --repo <owner/repo> <attachment_id>
```

- **Verwendung**:

```sh
x gh repo release attachment|asset download <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID (mit `x gh repo release attachment ls` abrufbar) |


### x gh repo release attachment downloadall

Alle Anhänge des angegebenen Releases herunterladen


- **Beispiele**:

Alle Anhänge aus dem Release mit der ID &lt;release_id&gt; im Repository &lt;owner/repo&gt; herunterladen

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Verwendung**:

```sh
x gh repo release attachment|asset downloadall <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |
