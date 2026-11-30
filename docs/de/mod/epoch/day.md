---
url: /de/mod/epoch/day.md
---
# x epoch day

Aktuelle ganzzahlige Tagesnummer (epoch/86400, innerhalb desselben Tages stabil)

## Beispiele

Beispiel: aktuelle ganzzahlige Tagesnummer

```sh
x epoch day
```

Beispiel: Tagesnummer als Pfadsegment verwenden (gut für nach Tagen gruppierte Archive)

```sh
mkdir -p "$HOME/data/$(x epoch day)"
```

## Verwendung

```sh
x epoch day|day_
```