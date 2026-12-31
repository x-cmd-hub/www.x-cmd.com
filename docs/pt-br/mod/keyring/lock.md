---
url: /pt-br/mod/keyring/lock.md
---
# x keyring lock

Opcional, bloqueio real no macOS; outros sistemas no-op + aviso

## Exemplo

Bloqueio real no macOS; Linux / Windows gerenciados pelo daemon, no-op + aviso

```sh
x keyring lock
```

Bloqueio de tela do Windows (macOS / Linux usam o nativo: Cmd-Ctrl-Q / Super-L)

```sh
x keyring lock --screen
```

## Uso

```sh
x keyring lock
```