---
url: /pl/mod/osv/sarif.md
---
# x osv sarif

Używa osv-scanner do skanowania pakietów zainstalowanych w systemie lub zależności lokalnych projektów i generowania jednolitego raportu SARIF

## Przykłady

Skanować pakiety zainstalowane przez apt i wygenerować jednolity raport SARIF

```sh
x osv sarif dpkg
```

Skanować zależności projektów npm w określonym katalogu i wygenerować jednolity raport SARIF

```sh
x osv sarif npm project/dir/
```

Wygeneruj jednolity raport SARIF w formacie JSON, skanując zależności projektów pip w określonym katalogu

```sh
x osv sarif pip project/dir/ --json
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x osv sarif auto](#x-osv-sarif-auto) | Automatycznie skanować podatności systemu i projektów (obecnie obsługiwane jest wyłącznie automatyczne skanowanie projektów pip i npm) |
| [x osv sarif dpkg](#x-osv-sarif-dpkg) | Skanować pakiety dpkg |
| [x osv sarif apk](#x-osv-sarif-apk) | Skanować pakiety apk |
| [x osv sarif docker](#x-osv-sarif-docker) | Skanować obrazy Dockera |
| [x osv sarif pip](#x-osv-sarif-pip) | Skanować projekty pip |
| [x osv sarif npm](#x-osv-sarif-npm) | Skanować projekty npm |


### x osv sarif auto

Automatycznie skanować podatności systemu i projektów (obecnie obsługiwane jest wyłącznie automatyczne skanowanie projektów pip i npm)


- **Użycie**:

```sh
x osv sarif auto
```

### x osv sarif dpkg

Skanować pakiety dpkg


- **Użycie**:

```sh
x osv sarif dpkg
```

### x osv sarif apk

Skanować pakiety apk


- **Użycie**:

```sh
x osv sarif apk
```

### x osv sarif docker

Skanować obrazy Dockera


- **Użycie**:

```sh
x osv sarif docker [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu Dockera |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--all` | Skanować wszystkie obrazy Dockera |


### x osv sarif pip

Skanować projekty pip


- **Użycie**:

```sh
x osv sarif pip [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka projektu |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yml` | Wyjście w formacie YAML |
| `--json` | Wyjście w formacie JSON |
| `--csv` | Wyjście w formacie CSV |


### x osv sarif npm

Skanować projekty npm


- **Użycie**:

```sh
x osv sarif npm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka projektu |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yml` | Wyjście w formacie YAML |
| `--json` | Wyjście w formacie JSON |
| `--csv` | Wyjście w formacie CSV |
