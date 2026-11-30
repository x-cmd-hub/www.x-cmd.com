---
url: /es/mod/shortcut/disable.md
---
# x shortcut disable

Deshabilitar los atajos

## Ejemplos

Deshabilitar el atajo llamado mac

```sh
x shortcut disable mac
```

Deshabilitar el atajo m en el sistema darwin

```sh
x shortcut disable --platform darwin m
```

Deshabilitar los atajos cuyo campo word sea igual a m

```sh
x shortcut disable --by word m
```

Deshabilitar todos los atajos cuyo campo x-cmd sea igual a mac

```sh
x shortcut disable --by x-cmd mac
```

Deshabilitar todos los atajos que apuntan a `ls -lah`

```sh
x shortcut disable --by cmd 'ls -lah'
```

Deshabilitar todos los atajos de la categoría openai

```sh
x shortcut disable --by category openai
```

## Uso

```sh
x shortcut disable [OPTIONS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--platform` |  | Deshabilitar solo los atajos de una plataforma específica |
| `--by` |  | Deshabilitar en lote por el campo especificado |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shortcut disable --set](#x-shortcut-disable-set) | Deshabilitar y establecer el atajo (ejecutar set si no se encuentra) |


### x shortcut disable --set

Deshabilitar y establecer el atajo (ejecutar set si no se encuentra)


- **Uso**:

```sh
x shortcut disable --set
```