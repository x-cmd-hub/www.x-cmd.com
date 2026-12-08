---
url: /pl/mod/osv/scanner.md
---
# x osv scanner

Skanowanie podatności za pomocą osv-scanner

## Przykłady

Skanować za pomocą osv-scanner projekty w Pythonie, Node.js i inne

```sh
x osv scanner project/dir/
```

Skanować za pomocą osv-scanner konkretne pliki w celu sprawdzenia pakietów, takich jak requirements.txt czy package-lock.json

```sh
x osv scanner --lockfile requirements.txt
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x osv scanner scan](#x-osv-scanner-scan) | Skanuje zależności różnych środowisk i porównuje je z bazą danych OSV |
| [x osv scanner fix](#x-osv-scanner-fix) | [EKSPERYMENTALNE] Skanuje manifest i/lub plik blokad w poszukiwaniu podatności i sugeruje zmiany naprawiające |


### x osv scanner scan

Skanuje zależności różnych środowisk i porównuje je z bazą danych OSV


- **Użycie**:

```sh
x osv scanner scan
```

### x osv scanner fix

[EKSPERYMENTALNE] Skanuje manifest i/lub plik blokad w poszukiwaniu podatności i sugeruje zmiany naprawiające


- **Użycie**:

```sh
x osv scanner fix
```