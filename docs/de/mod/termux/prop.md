---
url: /de/mod/termux/prop.md
---
# x termux prop

Gibt detaillierte Termux-Systemeigenschaften (nahezu tausend Einträge) aus, formatiert anhand der Ausgabe von getprop.

## Beispiele

Termux-Eigenschaften anzeigen, entspricht -&gt; x termux pp ls

```sh
x termux pp
```

Alle Termux-Eigenschaften ausgeben und mit grep nach einer bestimmten Eigenschaft filtern.

```sh
x termux pp | grep <property>
```

Alle Termux-Eigenschaften ausgeben und mit einem regulären Ausdruck nach Eigenschaften filtern, die mit "sms" beginnen, entspricht -&gt; x termux pp ls ^sms

```sh
x termux pp ^sms
```

Alle Termux-Eigenschaften im JSON-Format ausgeben und mit einem regulären Ausdruck nach Eigenschaften filtern, die mit "sms" beginnen, entspricht -&gt; x termux pp ls -j ^sms

```sh
x termux pp -j ^sms
```

Bestimmte Termux-Eigenschaft abrufen - gsm.sim.operator.alpha, entspricht -&gt; getprop gsm.sim.operator.alpha

```sh
x termux pp get gsm.sim.operator.alpha
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x termux prop ls](#x-termux-prop-ls) | Alle Termux-Eigenschaften ausgeben -&gt; Dies ist der Standard-Unterbefehl von x termux pp. |
| [x termux prop get](#x-termux-prop-get) | Gibt bestimmte Termux-Eigenschaften aus, entspricht dem Befehl getprop. Benutzer können ebenso gut direkt getprop aufrufen. |


### x termux prop ls

Alle Termux-Eigenschaften ausgeben -&gt; Dies ist der Standard-Unterbefehl von x termux pp.


- **Beispiele**:

Alle Termux-Eigenschaften im JSON-Format ausgeben.

```sh
x termux pp ls -j
```

- **Verwendung**:

```sh
x termux prop|pp ls [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Regulärer Ausdruck zum Filtern der Termux-Eigenschaftsinformationen. |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-j`, `--json` | Alle Termux-Eigenschaften im JSON-Format ausgeben. |
| `-y`, `--yml` | Alle Termux-Eigenschaften im YAML-Format ausgeben. |


### x termux prop get

Gibt bestimmte Termux-Eigenschaften aus, entspricht dem Befehl getprop. Benutzer können ebenso gut direkt getprop aufrufen.


- **Verwendung**:

```sh
x termux prop|pp get
```