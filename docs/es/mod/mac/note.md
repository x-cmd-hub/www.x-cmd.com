---
url: /es/mod/mac/note.md
---
# x mac note

Interfaz de línea de comandos para Apple Notes


::: tip
Si encuentras problemas de permisos al ejecutarlo por primera vez, ve a [Ajustes del Sistema] &gt; [Privacidad y seguridad] &gt; [Automatización] y concede a tu aplicación de terminal (p. ej., Terminal, iTerm, x, Alfred) permiso para acceder a la app Notas.
:::


## Ejemplos

Añadir una nota con el nombre note1

```sh
x mac note add note1
```

Abrir la nota llamada note1

```sh
x mac note open note1
```

Eliminar la nota llamada note1

```sh
x mac note rm note1
```

Listar todas las notas de Apple Notes

```sh
x mac note ls
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac note ls](#x-mac-note-ls) | Listar todos los memos de Apple Notes |
| [x mac note get](#x-mac-note-get) | Obtener información detallada de una nota específica |
| [x mac note open](#x-mac-note-open) | Abrir una nota por su nombre |
| [x mac note open_new](#x-mac-note-open-new) | Abrir una nueva nota en blanco |
| [x mac note add](#x-mac-note-add) | Añadir una nueva nota |
| [x mac note add_folder](#x-mac-note-add-folder) | Añadir una nueva carpeta |
| [x mac note rm](#x-mac-note-rm) | Eliminar una nota por su nombre |
| [x mac note rm_folder](#x-mac-note-rm-folder) | Eliminar una carpeta por su nombre |


### x mac note ls

Listar todos los memos de Apple Notes


- **Uso**:

```sh
x mac note ls
```

### x mac note get

Obtener información detallada de una nota específica


- **Ejemplos**:

Obtener información detallada sobre la nota titulada "note1"

```sh
x mac re get "note1"
```

- **Uso**:

```sh
x mac note get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | título de la nota |


### x mac note open

Abrir una nota por su nombre


- **Ejemplos**:

Abrir el memorando llamado note1

```sh
x mac note open note1
```

- **Uso**:

```sh
x mac note open|open_note <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la nota |


### x mac note open_new

Abrir una nueva nota en blanco


- **Uso**:

```sh
x mac note open_new
```

### x mac note add

Añadir una nueva nota


- **Ejemplos**:

Añadir un memorando llamado note1

```sh
x mac note add note1
```

Añadir un memorando llamado note1 a la carpeta x-cmd

```sh
x mac note add x-cmd note1
```

Añadir un memorando llamado note1 a la subcarpeta mac de la carpeta x-cmd

```sh
x mac note add x-cmd mac note1
```

- **Uso**:

```sh
x mac note add <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la carpeta principal |
| `#2` | nombre de la carpeta secundaria |
| `#3` | nombre de la nota |


### x mac note add_folder

Añadir una nueva carpeta


- **Ejemplos**:

Añadir una carpeta llamada x-cmd

```sh
x mac note add_folder x-cmd
```

Añadir una subcarpeta llamada mac a la carpeta x-cmd

```sh
x mac note add_folder x-cmd mac
```

- **Uso**:

```sh
x mac note add_folder <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la carpeta |
| `#2` | nombre de la carpeta secundaria |


### x mac note rm

Eliminar una nota por su nombre


- **Ejemplos**:

Eliminar el memorando llamado note1

```sh
x mac note rm note1
```

Eliminar el memorando llamado "note1" de la carpeta x-cmd

```sh
x mac note rm x-cmd note1
```

Eliminar el memorando note1 ubicado en la subcarpeta mac de la carpeta x-cmd

```sh
x mac note rm x-cmd mac note1
```

- **Uso**:

```sh
x mac note rm <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la carpeta principal |
| `#2` | nombre de la carpeta secundaria |
| `#3` | nombre de la nota |


### x mac note rm_folder

Eliminar una carpeta por su nombre


- **Ejemplos**:

Eliminar la carpeta x-cmd

```sh
x mac note rm_folder x-cmd
```

Eliminar el subdirectorio mac de la carpeta x-cmd

```sh
x mac note rm_folder x-cmd mac
```

- **Uso**:

```sh
x mac note rm_folder <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la carpeta |
| `#2` | nombre de la carpeta secundaria |
