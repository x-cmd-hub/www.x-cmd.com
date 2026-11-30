---
url: /de/mod/git/meta.md
---
# x git meta

git-Metainformationsabfrage

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x git meta info](#x-git-meta-info) | Metainformationen des aktuellen git-Repositorys ausgeben |
| [x git meta size](#x-git-meta-size) | Größe der aktuellen git-Metadaten ausgeben |
| [x git meta id](#x-git-meta-id) | Objekt-Hash-ID ausgeben |
| [x git meta branch](#x-git-meta-branch) | Aktuellen Branchnamen ausgeben |
| [x git meta tag](#x-git-meta-tag) | Git-Tag-Name des aktuellen HEAD ausgeben |
| [x git meta name](#x-git-meta-name) | Namen der Meta-Konfiguration ausgeben |
| [x git meta owner](#x-git-meta-owner) | Eigentümer von origin laut Konfiguration ausgeben |
| [x git meta path](#x-git-meta-path) | Pfad des origin-Repositorys laut Konfiguration ausgeben |
| [x git meta url](#x-git-meta-url) | origin-URL laut Konfiguration ausgeben |
| [x git meta root](#x-git-meta-root) | Meta-Root-Pfad ausgeben |
| [x git meta config](#x-git-meta-config) | Konfigurationsinhalt ausgeben |
| [x git meta sizetop](#x-git-meta-sizetop) | Git-Meta-Größe ausgeben |
| [x git meta lastfetch](#x-git-meta-lastfetch) | Zeitpunkt des letzten Abrufs ausgeben |
| [x git meta lastmodified](#x-git-meta-lastmodified) | Zeitpunkt der letzten Änderung ausgeben |
| [x git meta sincelastfetch](#x-git-meta-sincelastfetch) | Intervall zwischen aktueller Zeit und letztem Abruf ausgeben |
| [x git meta sincelastmodified](#x-git-meta-sincelastmodified) | Intervall zwischen aktueller Zeit und letzter Änderung ausgeben |
| [x git meta isclean](#x-git-meta-isclean) | Ausgeben, ob das Repository sauber ist |
| [x git meta commit](#x-git-meta-commit) | Alle Commits ausgeben |
| [x git meta blob](#x-git-meta-blob) | Blob-Objekt ausgeben |


### x git meta info

Metainformationen des aktuellen git-Repositorys ausgeben


- **Verwendung**:

```sh
x git meta info
```

### x git meta size

Größe der aktuellen git-Metadaten ausgeben


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x git meta size -H](#x-git-meta-size-h) | Größe der aktuellen git-Metadaten lesbar ausgeben |


### x git meta size -H

Größe der aktuellen git-Metadaten lesbar ausgeben


- **Verwendung**:

```sh
x git meta size -H
```

### x git meta id

Objekt-Hash-ID ausgeben


- **Verwendung**:

```sh
x git meta id <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Objekt angeben. Standard ist HEAD |


### x git meta branch

Aktuellen Branchnamen ausgeben


- **Verwendung**:

```sh
x git meta branch
```

### x git meta tag

Git-Tag-Name des aktuellen HEAD ausgeben


- **Verwendung**:

```sh
x git meta tag
```

### x git meta name

Namen der Meta-Konfiguration ausgeben


- **Verwendung**:

```sh
x git meta name
```

### x git meta owner

Eigentümer von origin laut Konfiguration ausgeben


- **Verwendung**:

```sh
x git meta owner
```

### x git meta path

Pfad des origin-Repositorys laut Konfiguration ausgeben


- **Verwendung**:

```sh
x git meta path
```

### x git meta url

origin-URL laut Konfiguration ausgeben


- **Verwendung**:

```sh
x git meta url
```

### x git meta root

Meta-Root-Pfad ausgeben


- **Verwendung**:

```sh
x git meta root
```

### x git meta config

Konfigurationsinhalt ausgeben


- **Verwendung**:

```sh
x git meta config
```

### x git meta sizetop

Git-Meta-Größe ausgeben


- **Verwendung**:

```sh
x git meta sizetop
```

### x git meta lastfetch

Zeitpunkt des letzten Abrufs ausgeben


- **Verwendung**:

```sh
x git meta lastfetch
```

### x git meta lastmodified

Zeitpunkt der letzten Änderung ausgeben


- **Verwendung**:

```sh
x git meta lastmodified
```

### x git meta sincelastfetch

Intervall zwischen aktueller Zeit und letztem Abruf ausgeben


- **Verwendung**:

```sh
x git meta sincelastfetch
```

### x git meta sincelastmodified

Intervall zwischen aktueller Zeit und letzter Änderung ausgeben


- **Verwendung**:

```sh
x git meta sincelastmodified
```

### x git meta isclean

Ausgeben, ob das Repository sauber ist


- **Verwendung**:

```sh
x git meta isclean
```

### x git meta commit

Alle Commits ausgeben


- **Verwendung**:

```sh
x git meta commit
```

### x git meta blob

Blob-Objekt ausgeben


- **Verwendung**:

```sh
x git meta blob
```