---
url: /es/mod/termux/sms.md
---
# x termux sms

Gestión de SMS en el móvil.

## Ejemplos

enviar un mensaje de texto

```sh
x termux sms send -n <telephone number> <content>
```

Leer y listar el contenido de los SMS

```sh
x termux sms ls
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x termux sms send](#x-termux-sms-send) | enviar un mensaje de texto. |
| [x termux sms ls](#x-termux-sms-ls) | Leer y listar el contenido de los SMS (usando fzf para embellecerlos de forma predeterminada). |


### x termux sms send

enviar un mensaje de texto.


- **Uso**:

```sh
x termux sms send <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Contenido del SMS. |


### x termux sms ls

Leer y listar el contenido de los SMS (usando fzf para embellecerlos de forma predeterminada).


- **Uso**:

```sh
x termux sms ls
```