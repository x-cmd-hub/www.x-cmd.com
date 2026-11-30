---
url: /de/mod/eget/snap.md
---
# x eget snap

Sofort herunterladen und ausführen, ohne Installation in PATH; wie npx


::: tip
Der erste Lauf lädt herunter und cached lokal; nachfolgende Läufe haben keinen Netzwerk-Overhead.
:::

::: tip
--auto-check-update 1d: GitHub Release automatisch auf neue Versionen prüfen nach 1 Tag. Mindestintervall 5m; bei Fehlschlag dieselbe 5-Minuten-Sperrzeit vor dem nächsten Versuch.
:::


## Beispiele

ripgrep direkt ausführen

```sh
x eget snap BurntSushi/ripgrep --version
```

Dateien nach Erweiterung suchen

```sh
x eget snap sharkdp/fd -e py -e js .
```

fzf innerhalb von tmux ausführen

```sh
x eget snap junegunn/fzf --tmux
```

Täglich automatisch auf Updates prüfen

```sh
x eget snap --auto-check-update 1d BurntSushi/ripgrep --version
```

Eine bestimmte Version ausführen

```sh
x eget snap --tag 14.1.0 BurntSushi/ripgrep -- -V
```

Update-Prüfung erzwingen

```sh
x eget snap --update BurntSushi/ripgrep --version
```

## Verwendung

```sh
x eget snap [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--auto-check-update` |  | Regelmäßig GitHub Release auf neue Versionen prüfen (z. B. 1d, 1h, 5m, Minimum 5m) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--update` | Update-Prüfung erzwingen, Cache ignorieren |
| `-t`, `--tag` | Versionstag angeben |
| `-s`, `--system` | Zielplattform angeben (z. B. linux/amd64) |
| `-q`, `--quiet` | Stiller Modus |
