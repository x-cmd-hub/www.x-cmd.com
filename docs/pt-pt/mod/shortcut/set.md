---
url: /pt-pt/mod/shortcut/set.md
---
# x shortcut set

Define o nome do atalho e a string do comando de destino

## Exemplos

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

Definir o ficheiro de conclusão advise para `xd`

```sh
x shortcut set --advise x-advise://docker/advise.jso xd
```

Definir o atalho chat na categoria openai

```sh
x shortcut set --category openai --x-cmd openai chat
```

## Utilização

```sh
x shortcut set [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--platform` |  | Restringir o atalho apenas a uma plataforma específica |
| `--cmd` |  | Especifica o comando a executar para o atalho. Não pode ser usado com "--x-cmd" ao mesmo tempo |
| `--x-cmd` |  | Especifica o comando do módulo x-cmd para o atalho. Não pode ser usado com "--cmd" ao mesmo tempo |
| `--category` |  | Especifica a categoria do nome do atalho |
| `--advise` |  | Especifica o ficheiro de conclusão advise para o nome do atalho |
| `--status` |  | Especifica o estado do nome do atalho |
