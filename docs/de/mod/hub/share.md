---
url: /de/mod/hub/share.md
---
# x hub share

Freigabelinks für Cloud-Dateien verwalten (Standard: erstellen).

Wenn der Dateiname auf .zip endet, entpackt das Backend sie automatisch in eine Mehrfachdatei-Freigabe; andernfalls wird eine Einzeldatei-Freigabe erstellt.

## Beispiele

Dauerhaften Freigabelink für die Cloud-Datei me:demo/example.txt erstellen

```sh
x hub share demo/example.txt
```

Freigabelink mit 1 Stunde Gültigkeit für die Cloud-Datei me:demo/example.txt erstellen

```sh
x hub share --expires 3600 demo/example.txt
```

Passwortgeschützten Freigabelink für die Cloud-Datei me:demo/example.txt erstellen

```sh
x hub share --password <password> demo/example.txt
```

Lokale Datei ./local.txt direkt hochladen, um eine Freigabe zu erstellen (sie wird nicht in die Cloud-Bibliothek aufgenommen)

```sh
x hub share --file ./local.txt
```

Lokales Bild direkt hochladen und album/photo.jpg als Anzeigepfad in der URL verwenden

```sh
x hub share --file ./photo.jpg --path album/photo.jpg
```

Mehrfachdatei-Freigabelink für eine Cloud-ZIP-Datei erstellen (das Backend entpackt anhand der Endung .zip automatisch)

```sh
x hub share <path/to/archive.zip>
```

Lokale Datei site.zip direkt hochladen und automatisch entpacken, um einen Mehrfachdatei-Freigabelink zu erstellen

```sh
x hub share --file ./site.zip
```

Eine ZIP-Datei direkt hochladen, main.html als Einstieg festlegen und einen vorhandenen Ordner gleichen Namens überschreiben

```sh
x hub share --file ./site.zip --entry main.html --force
```

## Verwendung

```sh
x hub share [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zur Cloud-Datei (Referenzmodus) |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hub share ls](#x-hub-share-ls) | Alle Freigabelinks auflisten |
| [x hub share rm](#x-hub-share-rm) | Einen Freigabelink löschen |
| [x hub share update](#x-hub-share-update) | Einstellungen des Freigabelinks aktualisieren |


### x hub share ls

Alle Freigabelinks auflisten


- **Beispiele**:

Alle Freigabelinks auflisten

```sh
x hub share ls
```

Alle Freigabelinks im JSON-Format auflisten

```sh
x hub share ls --json
```

Freigabelinks im angegebenen Speicher auflisten

```sh
x hub share ls --space <name>
```

- **Verwendung**:

```sh
x hub share ls
```

### x hub share rm

Einen Freigabelink löschen


- **Beispiele**:

Freigabelink &lt;fileId&gt; löschen

```sh
x hub share rm <fileId>
```

- **Verwendung**:

```sh
x hub share rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Datei-ID |


### x hub share update

Einstellungen des Freigabelinks aktualisieren


- **Beispiele**:

Festlegen, dass Freigabelink &lt;fileId&gt; eine Anmeldung erfordert

```sh
x hub share update --require-login <fileId>
```

Ablauf von Freigabelink &lt;fileId&gt; auf 1 Stunde zurücksetzen

```sh
x hub share update --expires 3600 <fileId>
```

Zugriffspasswort für Freigabelink &lt;fileId&gt; festlegen

```sh
x hub share update --password <password> <fileId>
```

Zugriffspasswort für Freigabelink &lt;fileId&gt; entfernen

```sh
x hub share update --remove-password <fileId>
```

- **Verwendung**:

```sh
x hub share update <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Datei-ID |
