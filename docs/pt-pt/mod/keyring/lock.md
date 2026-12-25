---
url: /pt-pt/mod/keyring/lock.md
---
# x keyring lock

Opcional, bloqueio real no macOS; noutros sistemas no-op + aviso

## Exemplos

Bloqueio real no macOS; Linux / Windows geridos pelo daemon, no-op + aviso

```sh
x keyring lock
```

Bloqueio de ecrã do Windows (macOS / Linux usam o nativo: Cmd-Ctrl-Q / Super-L)

```sh
x keyring lock --screen
```

## Utilização

```sh
x keyring lock
```