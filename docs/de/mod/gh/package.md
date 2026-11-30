---
url: /de/mod/gh/package.md
---
# x gh package

GitHub-Packages-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh package ls](#x-gh-package-ls) | Pakete nach Besitzer auflisten |
| [x gh package info](#x-gh-package-info) | Paketinformationen ausgeben |
| [x gh package rm](#x-gh-package-rm) | Pakete entfernen |
| [x gh package tag](#x-gh-package-tag) | Paket-Tag-Verwaltung |


### x gh package ls

Pakete nach Besitzer auflisten


- **Beispiele**:

Container-bezogenen Pakete der Google-Organisation auf GitHub auflisten

```sh
x gh package ls --owner google --package_type container
```

- **Verwendung**:

```sh
x gh package ls
```

### x gh package info

Paketinformationen ausgeben


- **Beispiele**:

Informationen zum slo-generator-Paket anzeigen

```sh
x gh package info --owner google --package_type container slo-generator
```

- **Verwendung**:

```sh
x gh package info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name des Pakets |


### x gh package rm

Pakete entfernen


- **Beispiele**:

slo-generator-Paket entfernen

```sh
x gh package rm --yes --owner google --package_type container slo-generator
```

- **Verwendung**:

```sh
x gh package rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name des Pakets |


### x gh package tag

Paket-Tag-Verwaltung


- **Beispiele**:

Alle Tags von slo-generator auflisten

```sh
x gh package tag ls --owner google --package_name slo-generator --package_type container
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gh package tag ls](#x-gh-package-tag-ls) | Paket-Tags nach Besitzer auflisten |
| [x gh package tag info](#x-gh-package-tag-info) | Tag-Informationen der Pakete des Besitzers abrufen |
| [x gh package tag rm](#x-gh-package-tag-rm) | Paket-Tags des Besitzers entfernen |


### x gh package tag ls

Paket-Tags nach Besitzer auflisten


- **Verwendung**:

```sh
x gh package tag ls
```

### x gh package tag info

Tag-Informationen der Pakete des Besitzers abrufen


- **Beispiele**:

Tag für das slo-generator-Paket abrufen, Tag-ID 179480285

```sh
x gh package tag info  --owner google --package_name slo-generator --package_type container 179480285
```

- **Verwendung**:

```sh
x gh package tag info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketversions-ID (mit `x gh package tag ls` ermitteln) |


### x gh package tag rm

Paket-Tags des Besitzers entfernen


- **Beispiele**:

Tag für das slo-generator-Paket entfernen, Tag-ID 179480285

```sh
x gh package tag rm  --owner google --package_name slo-generator --package_type container 179480285
```

- **Verwendung**:

```sh
x gh package tag rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketversions-ID (mit `x gh package tag ls` ermitteln) |
