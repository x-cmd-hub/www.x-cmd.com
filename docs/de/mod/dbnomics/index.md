---
url: /de/mod/dbnomics/index.md
---
# x dbnomics index

Lokalen Datensatzindex erzeugen und abfragen

## Beispiele

Beispiel: Vollständigen Datensatzindex von remote herunterladen

```sh
x dbnomics index generate
```

Beispiel: Alle indizierten Datensätze auflisten

```sh
x dbnomics index ls
```

Beispiel: Nach Datensätzen mit GDP suchen

```sh
x dbnomics index ls GDP
```

Beispiel: Eurostat-Datensätze mit grep filtern

```sh
x dbnomics index ls | grep Eurostat | head -20
```

## Verwendung

```sh
x dbnomics index
```