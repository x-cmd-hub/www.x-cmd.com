---
url: /de/mod/pwsh.md
---
# x pwsh

PowerShell aus WSL2- oder Git-Bash-Terminals aufrufen und eine All-in-One-Windows-Verwaltung für System, Prozesse und Datenträger bereitstellen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pwsh --repl](#x-pwsh-repl) | PowerShell-Interaktionsmodus aufrufen |
| [x pwsh computer](#x-pwsh-computer) | Computerstatus ändern |
| [x pwsh disk](#x-pwsh-disk) | Datenträgerverwaltung |
| [x pwsh ip](#x-pwsh-ip) | IP-Adressverwaltung |
| [x pwsh log](#x-pwsh-log) | Systemprotokollverwaltung |
| [x pwsh perf](#x-pwsh-perf) | Leistungsverwaltung |
| [x pwsh part](#x-pwsh-part) | Datenträgerpartitionverwaltung |
| [x pwsh path](#x-pwsh-path) | Systempfadverwaltung |
| [x pwsh ps](#x-pwsh-ps) | Systemprozessverwaltung |
| [x pwsh service](#x-pwsh-service) | Verwaltung von System-Hintergrunddiensten |
| [x pwsh kill](#x-pwsh-kill) | Einen oder mehrere laufende Prozesse beenden |
| [x pwsh lsof](#x-pwsh-lsof) | Computerinformationen abrufen |
| [x pwsh admin](#x-pwsh-admin) | Administratoridentität verwenden |
| [x pwsh setup](#x-pwsh-setup) | x-cmd in die PowerShell-Umgebung einbinden, kann nur in der Git-Bash-Umgebung verwendet werden |


### x pwsh --repl

PowerShell-Interaktionsmodus aufrufen


- **Verwendung**:

```sh
x pwsh --repl
```

### x pwsh computer

Computerstatus ändern


- **Verwendung**:

```sh
x pwsh computer
```

### x pwsh disk

Datenträgerverwaltung


- **Verwendung**:

```sh
x pwsh disk
```

### x pwsh ip

IP-Adressverwaltung


- **Verwendung**:

```sh
x pwsh ip [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-c`, `--csv` | IP-Adressdaten im CSV-Format anzeigen |
| `-j`, `--json` | IP-Adressdaten im JSON-Format anzeigen |
| `-l`, `--list` | IP-Adressdaten als Liste anzeigen |


### x pwsh log

Systemprotokollverwaltung


- **Verwendung**:

```sh
x pwsh log
```

### x pwsh perf

Leistungsverwaltung


- **Verwendung**:

```sh
x pwsh perf
```

### x pwsh part

Datenträgerpartitionverwaltung


- **Verwendung**:

```sh
x pwsh part
```

### x pwsh path

Systempfadverwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x pwsh path import](#x-pwsh-path-import) | Pfadinformationen des WSL2-Subsystems importieren |
| [x pwsh path ls](#x-pwsh-path-ls) | Datenträgerpartitionen auflisten |
| [x pwsh path gitbash](#x-pwsh-path-gitbash) | Pfad zu bash.exe von Git Bash ermitteln |


### x pwsh path import

Pfadinformationen des WSL2-Subsystems importieren


- **Verwendung**:

```sh
x pwsh path import|import2wsl
```

### x pwsh path ls

Datenträgerpartitionen auflisten


- **Verwendung**:

```sh
x pwsh path ls
```

### x pwsh path gitbash

Pfad zu bash.exe von Git Bash ermitteln


- **Verwendung**:

```sh
x pwsh path gitbash [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--unix` | Pfad im Unix-Stil ausgeben |
| `--windows` | Pfad im Windows-Stil ausgeben (Standard) |


### x pwsh ps

Systemprozessverwaltung


- **Verwendung**:

```sh
x pwsh ps
```

### x pwsh service

Verwaltung von System-Hintergrunddiensten


- **Verwendung**:

```sh
x pwsh service
```

### x pwsh kill

Einen oder mehrere laufende Prozesse beenden


- **Verwendung**:

```sh
x pwsh kill
```

### x pwsh lsof

Computerinformationen abrufen


- **Verwendung**:

```sh
x pwsh lsof
```

### x pwsh admin

Administratoridentität verwenden


- **Verwendung**:

```sh
x pwsh admin
```

### x pwsh setup

x-cmd in die PowerShell-Umgebung einbinden, kann nur in der Git-Bash-Umgebung verwendet werden


- **Verwendung**:

```sh
x pwsh setup|--setup
```