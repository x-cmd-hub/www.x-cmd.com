---
url: /de/mod/install/--report.md
---
# x install --report

Die neueste Projektkarte (Beliebtheit, letzte Aktivität, Scorecard) für eine Software darstellen


::: tip Ruft latest.card.yml von x-cmd-install-stat ab; für einen Tag zwischengespeichert, damit die fzf-Vorschau nicht ständig neu lädt.
Dies ist zugleich das, was der fzf-Auswahlbereich rechts anzeigt.
:::


## Beispiele

Die neueste Projektkarte für jq darstellen

```sh
x install --report jq
```

Das rohe Karten-YAML für jq ausgeben

```sh
x install --report --yml jq
```

## Verwendung

```sh
x install --report [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name der abzufragenden Software |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yml` | Das rohe Karten-YAML anstelle der gerenderten Karte ausgeben |
