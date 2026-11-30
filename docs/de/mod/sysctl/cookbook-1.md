---
url: /de/mod/sysctl/cookbook-1.md
---

# x sysctl | Erweiterter Kernel-Parameter-Viewer

`sysctl` ist der Befehl zum Ansehen und Ändern von Kernel-Parametern, doch die Ausgabe des nativen Befehls ist umständlich und schwer lesbar. **x sysctl** bietet eine intuitivere interaktive Oberfläche und macht das Prüfen von Kernel-Parametern einfach und effizient.

## Schnellstart

### Interaktives Browsen (Standard)

```bash
x sysctl
```

Startet eine interaktive TUI-Oberfläche im Terminal:
- Mit den Pfeiltasten navigieren
- Parameternamen und aktuelle Werte werden in Echtzeit angezeigt
- Zum Beenden `q` drücken

### Nach bestimmten Parametern suchen

```bash
x sysctl fz
```

Startet die interaktive fzf-Suche:
- Schlüsselwörter eingeben, um in Echtzeit zu filtern (z. B. `vm` für VM-bezogene Parameter)
- Unterstützt unscharfe Suche (Fuzzy Matching)
- Eingabetaste drücken, um die Details des gewählten Parameters anzuzeigen

### Skriptverarbeitung (TSV-Format)

```bash
x sysctl --tsv
```

Ausgabe im TSV-Format, gut geeignet für Skripte:
```
vm.swapusage	kern.osrevision	hw.memsize
...
```

## Typische Anwendungsfälle

### Speicherbezogene Parameter ansehen

```bash
x sysctl fz
# Dann tippe: memsize
```

Finde schnell speicherbezogene Parameter wie `hw.memsize`, `hw.memsize_usable`.

### Systemversions-Informationen prüfen

```bash
x sysctl | grep kern.osrelease
```

### Alle Parameter in eine Datei exportieren

```bash
x sysctl --tsv > sysctl_all.txt
```

## Vergleich der Ausgabeformate

| Format | Befehl | Anwendungsfall |
|--------|---------|---------------|
| **TUI** | `x sysctl` | Interaktives Browsen |
| **TSV** | `x sysctl --tsv` | Skriptverarbeitung |
| **CSV** | `x sysctl --csv` | Import in Tabellen |
| **Raw** | `x sysctl --raw` | Rohformat |

## Vergleich mit dem nativen sysctl

| Funktion | Natives sysctl | x sysctl |
|----------|-----------------|----------|
| Interaktives Browsen | ❌ | ✅ TUI-Oberfläche |
| Unscharfe Suche | ❌ | ✅ fzf-Unterstützung |
| Strukturierte Ausgabe | ❌ | ✅ TSV/CSV |
| Alle Parameter anzeigen | `sysctl -a` | `x sysctl --tsv` |

## Hinweise

- **Nur-Lese-Modus**: x sysctl dient hauptsächlich dem Ansehen von Parametern; zum Ändern brauchst du weiterhin das native `sysctl`
- **Berechtigungen**: Manche sensiblen Parameter lassen sich nur mit Root-Rechten ansehen
- **macOS vs. Linux**: Die Parameternamen unterscheiden sich, x sysctl passt sich automatisch an
