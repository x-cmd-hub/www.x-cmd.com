---
url: /pl/mod/shortcut/compile.md
---
# x shortcut compile

Skompiluj konfigurację skrótów do plików kodu dla konkretnej powłoki

## Przykłady

Skompiluj skróty do kodu aliasów bash

```sh
x shortcut compile bash
```

Skompiluj skróty do kodu aliasów zsh

```sh
x shortcut compile zsh
```

Skompiluj skróty do kodu aliasów fish

```sh
x shortcut compile fish
```

Skompiluj skróty do kodu aliasów nu

```sh
x shortcut compile nu
```

Skompiluj skróty do kodu aliasów xonsh

```sh
x shortcut compile xonsh
```

Skompiluj skróty do kodu aliasów elvish

```sh
x shortcut compile elvish
```

Skompiluj skróty dla wszystkich obsługiwanych powłok

```sh
x shortcut compile all
```

## Użycie

```sh
x shortcut compile <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa powłoki lub 'all'<br>`all` &#124; `bash` &#124; `zsh` &#124; `posixshell` &#124; `fish` ... |
