---
url: /es/mod/shortcut/enable.md
---
# x shortcut enable

Habilitar los atajos

## Ejemplos

Habilitar el atajo llamado mac

```sh
x shortcut enable mac
```

Habilitar el atajo m en el sistema darwin

```sh
x shortcut enable --platform darwin m
```

Habilitar todos los atajos cuyo campo x-cmd sea igual a mac

```sh
x shortcut enable --by x-cmd mac
```

Habilitar todos los atajos de la categoría openai

```sh
x shortcut enable --by category openai
```

## Uso

```sh
x shortcut enable [OPTIONS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--platform` |  | Habilitar solo los atajos de una plataforma específica |
| `--by` |  | Habilitar en lote por el campo especificado |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shortcut enable --set](#x-shortcut-enable-set) | Habilitar y establecer el atajo (ejecutar set si no se encuentra) |


### x shortcut enable --set

Habilitar y establecer el atajo (ejecutar set si no se encuentra)


- **Uso**:

```sh
x shortcut enable --set
```