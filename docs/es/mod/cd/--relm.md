---
url: /es/mod/cd/--relm.md
---
# x cd --relm

Gestión de relm


::: tip El nombre relm [ws&#124;git&#124;nm&#124;lm] ya está en uso.
:ws   apunta al directorio raíz actual del espacio de trabajo de .x-cmd

  :git  apunta al directorio .git actual

  :nm   apunta al directorio .node_modules actual

  :lm   apunta al directorio .lua_modules actual
:::


## Ejemplos

Listar todos los valores de relm definidos en el entorno

```sh
c -r ls
```

Obtener el directorio relm llamado git

```sh
c -r get git
```

Definir el alias de rutas personalizadas y redirigir al directorio correspondiente

```sh
c -r set t /path/to/directory
c :t

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cd --relm ls](#x-cd-relm-ls) | Listar los relm predefinidos y personalizados |
| [x cd --relm set](#x-cd-relm-set) | Establecer un directorio relm personalizado |
| [x cd --relm get](#x-cd-relm-get) | Obtener el directorio relm especificado |
| [x cd --relm rm](#x-cd-relm-rm) | Eliminar el directorio relm especificado |
| [x cd --relm cd](#x-cd-relm-cd) | Ir al directorio relm especificado |


### x cd --relm ls

Listar los relm predefinidos y personalizados


- **Uso**:

```sh
x cd --relm|-r ls
```

### x cd --relm set

Establecer un directorio relm personalizado


- **Uso**:

```sh
x cd --relm|-r set <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del relm |
| `#2` | Ruta del directorio |


### x cd --relm get

Obtener el directorio relm especificado


- **Uso**:

```sh
x cd --relm|-r get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del relm |


### x cd --relm rm

Eliminar el directorio relm especificado


- **Uso**:

```sh
x cd --relm|-r rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del relm |


### x cd --relm cd

Ir al directorio relm especificado


- **Uso**:

```sh
x cd --relm|-r cd <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del relm |
