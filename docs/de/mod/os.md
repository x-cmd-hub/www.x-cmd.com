---
url: /de/mod/os.md
---
# x os

Anzeige von Betriebssysteminformationen wie Name, Architektur, Release,

Laufzeit, Lastdurchschnitt und mehr. Bietet außerdem Verknüpfungen zu

verwandten Modulen wie hostname, CPU-Byte-Reihenfolge und path.


::: tip Die Varianten 'name_', 'arch_', 'uname_' und 'uptime_' liefern Werte über die
x_-Variable für effizientes Skripting. Die Varianten 'getname_' und 'getarch_'

umgehen den Zwischenspeicher.
:::

::: tip Unterstützte Parameter für 'x os is': linux, darwin, win, wsl, termux, gitbash,
sunos, freebsd, openbsd, aix. Dabei prüft wsl die WSL-Umgebung (über WSL_INTEROP),

termux das Termux-Android-Terminal, gitbash die Git-Bash-Umgebung (über MSYSTEM),

und die übrigen entsprechen dem Betriebssystemnamen (win umfasst CYGWIN/MSYS/MINGW/Windows).
:::


## Beispiele

Beispiel: Aktuellen Betriebssystemnamen anzeigen

```sh
x os name
```

Beispiel: Aktuelle Architektur anzeigen

```sh
x os arch
```

Test: Prüfen, ob das System Linux ist (gibt 0/1 zurück)

```sh
x os is linux
```

Test: Prüfen, ob in einer WSL-Umgebung ausgeführt wird

```sh
x os is wsl
```

Beispiel: Systemlaufzeit anzeigen

```sh
x os uptime
```

Beispiel: Systemlastdurchschnitt anzeigen

```sh
x os loadavg
```

Beispiel: Informationen zur Betriebssystem-Release anzeigen

```sh
x os release
```

Beispiel: Kurzen Hostnamen anzeigen (über das hostname-Modul)

```sh
x os hostname --short
```

Beispiel: Byte-Reihenfolge des Systems anzeigen (über das cpu-Modul)

```sh
x os endianness
```

Beispiel: PATH-Variablen auflisten (über das path-Modul)

```sh
x os path
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x os name](/de/mod/os/name.md) | Aktuellen Betriebssystemnamen anzeigen |
| [x os name_](/de/mod/os/name_.md) | Betriebssystemnamen über die x_-Variable zurückgeben (zwischengespeichert, zur Skriptnutzung) |
| [x os getname_](/de/mod/os/getname_.md) | Betriebssystemnamen über die x_-Variable zurückgeben (ohne Zwischenspeicher, direkte Erkennung) |
| [x os arch](/de/mod/os/arch.md) | Aktuelle Systemarchitektur anzeigen |
| [x os arch_](/de/mod/os/arch_.md) | Architektur über die x_-Variable zurückgeben (zwischengespeichert, zur Skriptnutzung) |
| [x os getarch_](/de/mod/os/getarch_.md) | Architektur über die x_-Variable zurückgeben (ohne Zwischenspeicher, direkte Erkennung) |
| [x os uname](/de/mod/os/uname.md) | Aktuellen uname-Wert anzeigen |
| [x os uname_](/de/mod/os/uname_.md) | uname über die x_-Variable zurückgeben (zwischengespeichert, zur Skriptnutzung) |
| [x os is](/de/mod/os/is.md) | Prüfen, ob das System dem angegebenen Typ entspricht, gibt 0 oder 1 zurück |
| [x os lsname](/de/mod/os/lsname.md) | Alle unterstützten Betriebssystemnamen auflisten |
| [x os lsarch](/de/mod/os/lsarch.md) | Alle unterstützten Architekturnamen auflisten |
| [x os lsuname](/de/mod/os/lsuname.md) | Alle unterstützten uname-Werte auflisten |
| [x os release](/de/mod/os/release.md) | Detaillierte Informationen zur System-Release anzeigen |
| [x os rname](/de/mod/os/rname.md) | Namen der System-Release anzeigen |
| [x os uptime](/de/mod/os/uptime.md) | Systemlaufzeit in Sekunden anzeigen |
| [x os uptime_](/de/mod/os/uptime_.md) | Laufzeit in Sekunden über die x_-Variable zurückgeben (zwischengespeichert, zur Skriptnutzung) |
| [x os loadavg](/de/mod/os/loadavg.md) | Systemlastdurchschnitt anzeigen (1 Min., 5 Min., 15 Min.) |
| [x os hostname](/de/mod/os/hostname.md) | System-Hostnamen anzeigen (Verknüpfung zum hostname-Modul) |
| [x os path](/de/mod/os/path.md) | PATH-Umgebungsvariablen auflisten (Verknüpfung zum path-Modul) |
| [x os cpu](/de/mod/os/cpu.md) | CPU-Informationen anzeigen (Verknüpfung zum cpu-Modul) |
