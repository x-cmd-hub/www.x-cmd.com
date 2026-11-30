---
url: /es/mod/shortcut/set.md
---
# x shortcut set

Establezca el nombre del atajo y la cadena de comando de destino

## Ejemplos

Establecer `xd` como atajo para `x docker`

```sh
x shortcut set --x-cmd docker xd
```

Establecer `m` como atajo para `x mac`

```sh
x shortcut set --x-cmd mac m
```

Establecer `ll` como atajo para `ls -lah`

```sh
x shortcut set --cmd 'ls -lah' ll
```

Establecer `dps` como atajo para `x docker ps`

```sh
x shortcut set --x-cmd 'docker ps' dps
```

Establecer `gs` como atajo para `git status`

```sh
x shortcut set --cmd 'git status' gs
```

Establecer `gl` como atajo para `git log --oneline -20`

```sh
x shortcut set --cmd 'git log --oneline -20' gl
```

Establecer el archivo de finalización advise para `xd`

```sh
x shortcut set --advise x-advise://docker/advise.jso xd
```

Establecer el atajo chat bajo la categoría openai

```sh
x shortcut set --category openai --x-cmd openai chat
```

## Uso

```sh
x shortcut set [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--platform` |  | Restringir el atajo solo a una plataforma específica |
| `--cmd` |  | Especifique el comando que se ejecutará para el atajo. No se puede usar con "--x-cmd" al mismo tiempo |
| `--x-cmd` |  | Especifique el comando del módulo x-cmd para el atajo. No se puede usar con "--cmd" al mismo tiempo |
| `--category` |  | Especifique la categoría del nombre del atajo |
| `--advise` |  | Especifique el archivo de finalización advise para el nombre del atajo |
| `--status` |  | Especifique el estado del nombre del atajo |
