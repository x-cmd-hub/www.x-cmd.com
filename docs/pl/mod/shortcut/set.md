---
url: /pl/mod/shortcut/set.md
---
# x shortcut set

Ustaw nazwę skrótu i docelowy ciąg poleceń

## Przykłady

Ustaw `xd` jako skrót dla `x docker`

```sh
x shortcut set --x-cmd docker xd
```

Ustaw `m` jako skrót dla `x mac`

```sh
x shortcut set --x-cmd mac m
```

Ustaw `ll` jako skrót dla `ls -lah`

```sh
x shortcut set --cmd 'ls -lah' ll
```

Ustaw `dps` jako skrót dla `x docker ps`

```sh
x shortcut set --x-cmd 'docker ps' dps
```

Ustaw `gs` jako skrót dla `git status`

```sh
x shortcut set --cmd 'git status' gs
```

Ustaw `gl` jako skrót dla `git log --oneline -20`

```sh
x shortcut set --cmd 'git log --oneline -20' gl
```

Ustaw plik uzupełniania advise dla `xd`

```sh
x shortcut set --advise x-advise://docker/advise.jso xd
```

Ustaw skrót chat w kategorii openai

```sh
x shortcut set --category openai --x-cmd openai chat
```

## Użycie

```sh
x shortcut set [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--platform` |  | Ogranicz skrót tylko do wskazanej platformy |
| `--cmd` |  | Określ polecenie wykonywane przez skrót. Nie można używać jednocześnie z "--x-cmd" |
| `--x-cmd` |  | Określ polecenie modułu x-cmd dla skrótu. Nie można używać jednocześnie z "--cmd" |
| `--category` |  | Określ kategorię nazwy skrótu |
| `--advise` |  | Określ plik uzupełniania advise dla nazwy skrótu |
| `--status` |  | Określ stan nazwy skrótu |
