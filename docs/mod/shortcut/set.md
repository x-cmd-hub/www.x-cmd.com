---
url: /mod/shortcut/set.md
---
# x shortcut set

Set the shortcut name and its target command string

## Examples

Set `xd` as a shortcut for `x docker`

```sh
x shortcut set --x-cmd docker xd
```

Set `m` as a shortcut for `x mac`

```sh
x shortcut set --x-cmd mac m
```

Set `ll` as a shortcut for `ls -lah`

```sh
x shortcut set --cmd 'ls -lah' ll
```

Set `dps` as a shortcut for `x docker ps`

```sh
x shortcut set --x-cmd 'docker ps' dps
```

Set `gs` as a shortcut for `git status`

```sh
x shortcut set --cmd 'git status' gs
```

Set `gl` as a shortcut for `git log --oneline -20`

```sh
x shortcut set --cmd 'git log --oneline -20' gl
```

Set the advise completion file for `xd`

```sh
x shortcut set --advise x-advise://docker/advise.jso xd
```

Set chat shortcut under openai category

```sh
x shortcut set --category openai --x-cmd openai chat
```

## Usage

```sh
x shortcut set [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--platform` |  | Restrict shortcut to specific platform only |
| `--cmd` |  | Specify the command to execute for the shortcut. Cannot be used with "--x-cmd" at the same time |
| `--x-cmd` |  | Specify the x-cmd module command for the shortcut. Cannot be used with "--cmd" at the same time |
| `--category` |  | Specify the category of the shortcut name |
| `--advise` |  | Specify the advise completion file for the shortcut name |
| `--status` |  | Specify the status of the shortcut name |
