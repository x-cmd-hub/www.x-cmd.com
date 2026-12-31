---
url: /pt-br/mod/shortcut/set.md
---
# x shortcut set

Defina o nome do atalho e a string de comando de destino

## Exemplo

Definir `xd` como atalho para `x docker`

```sh
x shortcut set --x-cmd docker xd
```

Definir `m` como atalho para `x mac`

```sh
x shortcut set --x-cmd mac m
```

Definir `ll` como atalho para `ls -lah`

```sh
x shortcut set --cmd 'ls -lah' ll
```

Definir `dps` como atalho para `x docker ps`

```sh
x shortcut set --x-cmd 'docker ps' dps
```

Definir `gs` como atalho para `git status`

```sh
x shortcut set --cmd 'git status' gs
```

Definir `gl` como atalho para `git log --oneline -20`

```sh
x shortcut set --cmd 'git log --oneline -20' gl
```

Definir o arquivo de conclusão advise para `xd`

```sh
x shortcut set --advise x-advise://docker/advise.jso xd
```

Definir o atalho chat na categoria openai

```sh
x shortcut set --category openai --x-cmd openai chat
```

## Uso

```sh
x shortcut set [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--platform` |  | Restringir o atalho apenas a uma plataforma específica |
| `--cmd` |  | Especifique o comando a ser executado para o atalho. Não pode ser usado com "--x-cmd" ao mesmo tempo |
| `--x-cmd` |  | Especifique o comando do módulo x-cmd para o atalho. Não pode ser usado com "--cmd" ao mesmo tempo |
| `--category` |  | Especifique a categoria do nome do atalho |
| `--advise` |  | Especifique o arquivo de conclusão advise para o nome do atalho |
| `--status` |  | Especifique o status do nome do atalho |
