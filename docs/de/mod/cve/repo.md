---
url: /de/mod/cve/repo.md
---
# x cve repo

Ein vollständiges lokales Klon von CVEProject/cvelistV5 verwalten (veraltet)

## Beispiele

CVEProject/cvelistV5 in den lokalen Cache klonen oder abrufen

```sh
x cve repo update
```

In den lokalen cvelistV5-Klon wechseln (erstellt ihn, falls er fehlt)

```sh
x cve repo cd
```

Das rohe JSON einer einzelnen CVE-ID aus dem lokalen Klon ausgeben

```sh
x cve repo info CVE-2024-0001
```

Alle CVE-JSON-Dateipfade unter dem lokalen Klon ausgeben

```sh
x cve repo all
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cve repo update](#x-cve-repo-update) | CVEProject/cvelistV5 in den lokalen Cache klonen, falls es fehlt, sonst pullen |
| [x cve repo cd](#x-cve-repo-cd) | Sicherstellen, dass der lokale Klon existiert, und hineinwechseln |
| [x cve repo info](#x-cve-repo-info) | Das rohe JSON einer einzelnen CVE-ID aus dem lokalen Klon ausgeben |
| [x cve repo all](#x-cve-repo-all) | Alle CVE-JSON-Dateipfade unter dem lokalen Klon auflisten |


### x cve repo update

CVEProject/cvelistV5 in den lokalen Cache klonen, falls es fehlt, sonst pullen


- **Verwendung**:

```sh
x cve repo update
```

### x cve repo cd

Sicherstellen, dass der lokale Klon existiert, und hineinwechseln


- **Verwendung**:

```sh
x cve repo cd
```

### x cve repo info

Das rohe JSON einer einzelnen CVE-ID aus dem lokalen Klon ausgeben


- **Verwendung**:

```sh
x cve repo info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | CVE-ID, z. B. CVE-2024-0001 |


### x cve repo all

Alle CVE-JSON-Dateipfade unter dem lokalen Klon auflisten


- **Verwendung**:

```sh
x cve repo all
```