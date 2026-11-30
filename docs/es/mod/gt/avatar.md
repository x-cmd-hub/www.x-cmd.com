---
url: /es/mod/gt/avatar.md
---
# x gt avatar

Gestión de la libreta de direcciones del usuario

## Ejemplos

Añadir el usuario &lt;user_path&gt; a la libreta de direcciones de la sesión actual
Usar la &lt;key&gt; registrada en la libreta de direcciones &lt;user_path&gt; para añadir el usuario como colaborador del repositorio


```sh
x gt avatar add <key> <user_path>
x gt repo collaborator add --repo <owner_repo> <key>

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt avatar ls](#x-gt-avatar-ls) | Listar todas las libretas de direcciones de la sesión actual |
| [x gt avatar add](#x-gt-avatar-add) | Añadir o editar la clave y el valor en la libreta de direcciones |
| [x gt avatar get](#x-gt-avatar-get) | Obtener el valor del registro de la libreta por clave |


### x gt avatar ls

Listar todas las libretas de direcciones de la sesión actual


- **Uso**:

```sh
x gt avatar ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--raw` | Formato de salida como clave=valor |


### x gt avatar add

Añadir o editar la clave y el valor en la libreta de direcciones


- **Uso**:

```sh
x gt avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Clave de la libreta de direcciones |
| `#2` | Valor de la libreta de direcciones |


### x gt avatar get

Obtener el valor del registro de la libreta por clave


- **Uso**:

```sh
x gt avatar get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Clave de la libreta de direcciones |
