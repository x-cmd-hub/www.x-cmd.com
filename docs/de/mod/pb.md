---
url: /de/mod/pb.md
---
# x pb

Universelles Zwischenablage-Dienstprogramm für die Kommandozeile. Unterstützt macOS (pbcopy/pbpaste),

Windows (clip/powershell), Linux (xclip/xsel/wl-copy) und Termux.

Erkennt die Plattform automatisch und verwendet OSC52 für SSH-Sitzungen.


::: tip
Unterstützt: macOS(pbcopy), Windows(clip/PowerShell), Linux(xclip/xsel/wl-copy), Termux, SSH(OSC52)
:::


## Beispiele

Inhalt der Pipe in die Zwischenablage kopieren (Standard)

```sh
echo "hello" | x pb
```

Argumenttext in die Zwischenablage kopieren

```sh
x pb c hello world
```

Inhalt der Zwischenablage einfügen

```sh
x pb p
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pb c](/de/mod/pb/c.md) | Ausgabe der Befehlszeile in die Zwischenablage kopieren |
| [x pb p](/de/mod/pb/p.md) | Inhalt der Zwischenablage in die Befehlszeile einfügen |
