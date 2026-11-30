---
url: /de/mod/eget/download.md
---
# x eget download

Binärdatei herunterladen und installieren — das Standardverhalten; der Subbefehl kann weggelassen werden (`x eget <repo>`)

## Beispiele

Die Standard-Binärdatei in das aktuelle Verzeichnis herunterladen

```sh
x eget BurntSushi/ripgrep
```

In ein bestimmtes Verzeichnis herunterladen

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

Eine bestimmte Version herunterladen

```sh
x eget --tag v2.42.1 cli/cli
```

Plattformübergreifender Download

```sh
x eget --system linux/amd64 cli/cli
```

Nur herunterladen, Entpacken überspringen

```sh
x eget --download-only cli/cli
```

## Verwendung

```sh
x eget download [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--to` |  | Installationsverzeichnis (Standard: aktuelles Verzeichnis) |
| `-t`, `--tag` |  | Versions-Tag angeben |
| `-s`, `--system` |  | Zielplattform angeben (z. B. linux/amd64, darwin/arm64) |
| `--speed-limit` |  | Stillstands-Schwelle (Bytes/Sek.); unterhalb davon N Sekunden lang, Abbruch und erneuter Versuch über Mirror (Standard 50000) |
| `--speed-time` |  | Sekunden mit anhaltend langsamer Geschwindigkeit, bevor über einen Mirror abgebrochen wird (Standard 5) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--download-only` | Das Archiv nur nach tmp herunterladen, ohne Entpacken |
| `--source` | Quellcode-Tarball statt vorkompilierter Binärdatei herunterladen |
| `--pre-release` | Vorabversionen (Pre-Releases) zulassen |
| `--forge` | Forge angeben (github / gitlab / codeberg) |
| `-q`, `--quiet` | Stiller Modus |
| `--no-verify` | SHA-256-Prüfung überspringen |
| `--no-mirror` | eget-Hosting deaktivieren; durchgehend direkt herunterladen |
