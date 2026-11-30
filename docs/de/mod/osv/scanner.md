---
url: /de/mod/osv/scanner.md
---
# x osv scanner

Mit osv-scanner nach Schwachstellen suchen

## Beispiele

Mit osv-scanner Python-, Node.js- und andere Projekte scannen

```sh
x osv scanner project/dir/
```

Mit osv-scanner bestimmte Dateien wie requirements.txt oder package-lock.json auf enthaltene Pakete prüfen

```sh
x osv scanner --lockfile requirements.txt
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x osv scanner scan](#x-osv-scanner-scan) | Scannt die Abhängigkeiten verschiedener Medien und gleicht sie mit der OSV-Datenbank ab |
| [x osv scanner fix](#x-osv-scanner-fix) | [EXPERIMENTELL] Scannt ein Manifest und/oder eine Lock-Datei auf Schwachstellen und schlägt Änderungen zur Behebung vor |


### x osv scanner scan

Scannt die Abhängigkeiten verschiedener Medien und gleicht sie mit der OSV-Datenbank ab


- **Verwendung**:

```sh
x osv scanner scan
```

### x osv scanner fix

[EXPERIMENTELL] Scannt ein Manifest und/oder eine Lock-Datei auf Schwachstellen und schlägt Änderungen zur Behebung vor


- **Verwendung**:

```sh
x osv scanner fix
```