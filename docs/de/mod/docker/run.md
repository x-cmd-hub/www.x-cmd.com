---
url: /de/mod/docker/run.md
---
# x docker run

Einen neuen Container aus einem Image erstellen und ausführen

## Verwendung

```sh
x docker run [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Image |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--dind` | Der Container wurde mit `/var/run/docker.sock` eingehängt, wodurch er den Docker-Daemon steuern kann. |
| `--pwd` | Das aktuelle Verzeichnis wurde in das Verzeichnis `/p` des Containers eingehängt. |
| `--home` | Das Heimatverzeichnis wurde in das Verzeichnis `/h` des Containers eingehängt. |
| `-x` | x-cmd in einem neuen Container installieren |
