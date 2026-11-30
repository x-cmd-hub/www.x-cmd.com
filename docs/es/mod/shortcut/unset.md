---
url: /es/mod/shortcut/unset.md
---
# x shortcut unset

Eliminar un atajo

## Ejemplos

Eliminar el atajo llamado mac

```sh
x shortcut unset mac
```

Eliminar el atajo m en el sistema darwin

```sh
x shortcut unset --platform darwin m
```

Eliminar todos los atajos cuyo campo x-cmd sea igual a mac

```sh
x shortcut unset --by x-cmd mac
```

Eliminar todos los atajos que apuntan a `ls -lah`

```sh
x shortcut unset --by cmd 'ls -lah'
```

Eliminar todos los atajos de la categoría openai

```sh
x shortcut unset --by category openai
```

## Uso

```sh
x shortcut unset [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--platform` |  | Eliminar solo la configuración de atajos de una plataforma específica |
| `--by` |  | Buscar y eliminar por el campo especificado |
