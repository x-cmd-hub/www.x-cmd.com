---
url: /de/mod/hub/file.md
---
# x hub file

Dateiverwaltung — Dateien in die Cloud hochladen, herunterladen und anzeigen

## Beispiele

Alle Dateien im Ordner &lt;path&gt; des aktuellen Benutzers in der Cloud auflisten

```sh
x hub file ls <path>
```

Inhalt der Datei &lt;path&gt; des Benutzers &lt;username&gt; in der Cloud anzeigen

```sh
x hub file cat [<username>:]<path>
```

Link https://example.com/example.txt in die Cloud-Datei me:demo umwandeln

```sh
x hub file link https://example.com/example.txt demo
```

Lokale Datei &lt;local path&gt; in die Cloud &lt;remote path&gt; hochladen

```sh
x hub file put <local path> <remote path>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hub file ls](#x-hub-file-ls) | Alle Dateien oder Verzeichnisse im angegebenen Ordner des aktuellen Benutzers in der Cloud auflisten, Standard ist das Stammverzeichnis |
| [x hub file ll](#x-hub-file-ll) | Alle Dateien oder Verzeichnisse im angegebenen Ordner der Cloud des aktuellen Benutzers auflisten und erweiterte Dateimetadaten in Tabellenform anzeigen. |
| [x hub file cat](#x-hub-file-cat) | Inhalt der Cloud-Datei anzeigen |
| [x hub file put](#x-hub-file-put) | Datei in die Cloud hochladen, Standard sind private Dateien |
| [x hub file get](#x-hub-file-get) | Cloud-Dateien lokal herunterladen, Standard ist das aktuelle Verzeichnis |
| [x hub file link](#x-hub-file-link) | Einen URL-Link in eine Cloud-Datei umwandeln |
| [x hub file which](#x-hub-file-which) | Den Pfad aus dem lokalen Cache herunterladen und ausgeben, Standard-Cache 1 Stunde |
| [x hub file rm](#x-hub-file-rm) | Die Cloud-Datei löschen |
| [x hub file update](#x-hub-file-update) | Lokale Cache-Datei wird aktualisiert. |


### x hub file ls

Alle Dateien oder Verzeichnisse im angegebenen Ordner des aktuellen Benutzers in der Cloud auflisten, Standard ist das Stammverzeichnis


- **Beispiele**:

Alle Dateien oder Verzeichnisse im Ordner &lt;path&gt; des aktuellen Benutzers in der Cloud auflisten

```sh
x hub file ls <path>
```

Alle Dateien oder Verzeichnisse im Ordner &lt;path&gt; des aktuellen Benutzers in der Cloud rekursiv auflisten und erweiterte Dateimetadaten als Tabelle anzeigen

```sh
x hub file ls -R -l <path>
```

Alle Dateien oder Verzeichnisse im Stammverzeichnis des aktuellen Benutzers in der Cloud auflisten und erweiterte Dateimetadaten als Tabelle anzeigen

```sh
x hub file ls -l
```

- **Verwendung**:

```sh
x hub file ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ordnerpfad angeben |


### x hub file ll

Alle Dateien oder Verzeichnisse im angegebenen Ordner der Cloud des aktuellen Benutzers auflisten und erweiterte Dateimetadaten in Tabellenform anzeigen.


- **Verwendung**:

```sh
x hub file ll
```

### x hub file cat

Inhalt der Cloud-Datei anzeigen


- **Verwendung**:

```sh
x hub file cat <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Dateipfad |


### x hub file put

Datei in die Cloud hochladen, Standard sind private Dateien


- **Beispiele**:

Lokale Datei example.txt in die Cloud me:example.txt hochladen und als öffentliche Datei festlegen

```sh
x hub file put --public example.txt
```

Lokale Datei example.txt in die Cloud me:demo/example.txt hochladen

```sh
x hub file put example.txt demo/
```

Lokale Datei example.txt in die Cloud me:demo hochladen

```sh
x hub file put example.txt demo
```

- **Verwendung**:

```sh
x hub file put|upload [FLAGS] <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lokaler Dateipfad |
| `#2` | Cloud-Dateipfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--force`, `-f` | Erzwungenes Hochladen, auch wenn die Datei bereits existiert |
| `--public` | Als öffentliche Datei festlegen |


### x hub file get

Cloud-Dateien lokal herunterladen, Standard ist das aktuelle Verzeichnis


- **Beispiele**:

Cloud-Datei me:demo/example.txt lokal nach example.txt herunterladen, wenn kein lokaler Dateipfad angegeben ist, ist der Standard das aktuelle Verzeichnis

```sh
x hub file download demo/example.txt
```

Cloud-Datei me:demo/example.txt lokal nach example.txt herunterladen

```sh
x hub file download demo/example.txt example.txt
```

Cloud-Datei me:demo/example.txt lokal nach /tmp/example.txt herunterladen, wenn die lokale Datei bereits existiert, wird sie überschrieben

```sh
x hub file download -f demo/example.txt /tmp/
```

- **Verwendung**:

```sh
x hub file get|download <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Cloud-Dateipfad |
| `#2` | Lokaler Dateipfad |


### x hub file link

Einen URL-Link in eine Cloud-Datei umwandeln


- **Beispiele**:

Link https://example.com/example.txt in die Cloud-Datei me:demo umwandeln

```sh
x hub file link https://example.com/example.txt demo
```

- **Verwendung**:

```sh
x hub file link <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | URL-Link angeben (http/https wird unterstützt)<br>`http://` &#124; `https://` |
| `#2` | Pfad der Cloud-Datei angeben |


### x hub file which

Den Pfad aus dem lokalen Cache herunterladen und ausgeben, Standard-Cache 1 Stunde


- **Verwendung**:

```sh
x hub file which <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` |  |


### x hub file rm

Die Cloud-Datei löschen


- **Verwendung**:

```sh
x hub file rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` |  |


### x hub file update

Lokale Cache-Datei wird aktualisiert.


- **Verwendung**:

```sh
x hub file update <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Dateiname, der aktualisiert werden muss. |
