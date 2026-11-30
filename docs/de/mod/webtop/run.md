---
url: /de/mod/webtop/run.md
---
# x webtop run

Einen neuen Container aus einem webtop-Image erstellen und ausführen

## Beispiele

Einen ubuntu-kde-Desktop-System-Container aus einem webtop-Image erstellen

```sh
x webtop container run ubuntu-kde
```

Einen ubuntu-kde-Container erstellen und 007 als Suffix des Containers festlegen

```sh
x webtop container run --name 007 ubuntu-kde
```

Einen ubuntu-kde-Container erstellen und die Verwendung von Port 40001 festlegen

```sh
x webtop container run -p 40001 ubuntu-kde
```

## Verwendung

```sh
x webtop run <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | webtop-Image |
