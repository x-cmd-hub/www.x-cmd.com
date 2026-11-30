---
url: /de/mod/gt/repo-release.md
---
# x gt repo release

Repository-Release-Verwaltung

## Beispiele

Alle veröffentlichten Versionen des Repositorys x-cmd/x-cmd auflisten

```sh
x gt repo release ls -r x-cmd/x-cmd
```

Auf x-cmd/x-cmd den Release v1.1.0 mit der Beschreibung '# v1.1.0' im Branch main erstellen

```sh
x gt repo release create --repo x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

Eine Datei als Anhang zu einem Release des Repositorys x-cmd/x-cmd hochladen

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

Alle Anhänge eines Releases des Repositorys x-cmd/x-cmd auflisten

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo release ls](#x-gt-repo-release-ls) | Repository-Releases auflisten |
| [x gt repo release create](#x-gt-repo-release-create) | Repository-Release erstellen |
| [x gt repo release info](#x-gt-repo-release-info) | Detaillierte Informationen zum Repository anzeigen |
| [x gt repo release edit](#x-gt-repo-release-edit) | Release-Informationen aktualisieren |
| [x gt repo release rm](#x-gt-repo-release-rm) | Repository-Release entfernen |
| [x gt repo release latest](#x-gt-repo-release-latest) | Neueste Version anzeigen |
| [x gt repo release attachment](#x-gt-repo-release-attachment) | Verwaltung der Release-Anhänge eines Repositorys |


### x gt repo release ls

Repository-Releases auflisten


- **Beispiele**:

Alle veröffentlichten Versionen des x-cmd/x-cmd-Repositorys auflisten

```sh
x gt repo release ls -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x gt repo release ls
```

### x gt repo release create

Repository-Release erstellen


- **Beispiele**:

Release mit dem Namen v1.1.0 und der Beschreibung '# v1.1.0' im main-Branch von x-cmd/x-cmd erstellen

```sh
x gt repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Verwendung**:

```sh
x gt repo release create
```

### x gt repo release info

Detaillierte Informationen zum Repository anzeigen


- **Beispiele**:

Die Informationen für die Version mit der ID &lt;release_id&gt; im Repository x-cmd/x-cmd anzeigen

```sh
x gt repo release info -r x-cmd/x-cmd <release_id>
```

- **Verwendung**:

```sh
x gt repo release info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID (über `x gt repo release ls` ermitteln) |


### x gt repo release edit

Release-Informationen aktualisieren


- **Beispiele**:

Die Version mit der ID &lt;release_id&gt; als Vorabversion bearbeiten

```sh
x gt repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Verwendung**:

```sh
x gt repo release edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID (über `x gt repo release ls` ermitteln) |


### x gt repo release rm

Repository-Release entfernen


- **Beispiele**:

Die Version mit der ID &lt;release_id&gt; im Repository x-cmd/x-cmd entfernen

```sh
x gt repo release rm -r x-cmd/x-cmd <release_id>
```

- **Verwendung**:

```sh
x gt repo release rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID (über `x gt repo release ls` ermitteln) |


### x gt repo release latest

Neueste Version anzeigen


- **Beispiele**:

Neueste Version von x-cmd/x-cmd anzeigen

```sh
x gt repo release latest -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x gt repo release latest
```

### x gt repo release attachment

Verwaltung der Release-Anhänge eines Repositorys


- **Beispiele**:

&lt;file_path&gt; als Anhang zum Release &lt;release_id&gt; des Repositorys x-cmd/x-cmd hochladen

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

Alle Anhänge des Releases &lt;release_id&gt; des Repositorys x-cmd/x-cmd auflisten

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Anhang &lt;attachment_id&gt; aus dem Release &lt;release_id&gt; des Repositorys x-cmd/x-cmd entfernen

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt repo release attachment ls](#x-gt-repo-release-attachment-ls) | Release-Anhänge auflisten |
| [x gt repo release attachment info](#x-gt-repo-release-attachment-info) | Informationen zum Release-Anhang abrufen |
| [x gt repo release attachment upload](#x-gt-repo-release-attachment-upload) | Datei als Release-Anhang hochladen |
| [x gt repo release attachment download](#x-gt-repo-release-attachment-download) | Release-Anhang herunterladen |
| [x gt repo release attachment rm](#x-gt-repo-release-attachment-rm) | Release-Anhang entfernen |


### x gt repo release attachment ls

Release-Anhänge auflisten


- **Beispiele**:

Alle Anhänge des Releases &lt;release_id&gt; des Repositorys x-cmd/x-cmd auflisten

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Die Anhangsliste des Releases &lt;release_id&gt; als rohes JSON ausgeben

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id> --json
```

- **Verwendung**:

```sh
x gt repo release attachment|asset ls
```

### x gt repo release attachment info

Informationen zum Release-Anhang abrufen


- **Beispiele**:

Die Informationen des Anhangs &lt;attachment_id&gt; des Releases &lt;release_id&gt; des Repositorys x-cmd/x-cmd anzeigen

```sh
x gt repo release attachment info --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

- **Verwendung**:

```sh
x gt repo release attachment|asset info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID des Releases (über `x gt repo release attachment ls` ermitteln) |


### x gt repo release attachment upload

Datei als Release-Anhang hochladen



::: tip
Die Datei wird von stdin gelesen, indem `-` als &lt;file_path&gt; übergeben wird. Der Anhangsname verwendet standardmäßig den Dateinamen des Pfadarguments.
:::


- **Beispiele**:

&lt;file_path&gt; als Anhang zum Release &lt;release_id&gt; des Repositorys x-cmd/x-cmd hochladen

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

- **Verwendung**:

```sh
x gt repo release attachment|asset upload <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der hochzuladenden Anhangsdatei. `-` verwenden, um von stdin zu lesen |


### x gt repo release attachment download

Release-Anhang herunterladen


- **Beispiele**:

Anhang &lt;attachment_id&gt; aus dem Release &lt;release_id&gt; des Repositorys x-cmd/x-cmd in das aktuelle Verzeichnis herunterladen

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

Anhang &lt;attachment_id&gt; aus dem Release &lt;release_id&gt; des Repositorys x-cmd/x-cmd in das Verzeichnis ./dist herunterladen

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> --dir ./dist <attachment_id>
```

- **Verwendung**:

```sh
x gt repo release attachment|asset download <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID des Releases (über `x gt repo release attachment ls` ermitteln) |


### x gt repo release attachment rm

Release-Anhang entfernen


- **Beispiele**:

Anhang &lt;attachment_id&gt; aus dem Release &lt;release_id&gt; des Repositorys x-cmd/x-cmd entfernen

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Verwendung**:

```sh
x gt repo release attachment|asset rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID des Releases (über `x gt repo release attachment ls` ermitteln) |
