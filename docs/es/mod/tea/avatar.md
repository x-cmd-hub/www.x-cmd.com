---
url: /es/mod/tea/avatar.md
---
# x tea avatar

gestión de la libreta de direcciones de usuarios

## Ejemplos

Añadir el usuario &lt;user_path&gt; a la libreta de direcciones de la sesión actual

```sh
x tea avatar add <key> <user_path>
```

Usar &lt;key&gt; registrado en la libreta de direcciones &lt;user_path&gt; para añadir el usuario como colaborador del repositorio

```sh
x tea repo collaborator add --repo <owner_repo> <key>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tea avatar ls](#x-tea-avatar-ls) | Listar todas las librets de direcciones del registro de la sesión actual |
| [x tea avatar add](#x-tea-avatar-add) | Agregar o editar la clave y el valor en la libreta de direcciones |
| [x tea avatar get](#x-tea-avatar-get) | Obtener el valor del registro de la libreta de direcciones por clave |


### x tea avatar ls

Listar todas las librets de direcciones del registro de la sesión actual


- **Uso**:

```sh
x tea avatar ls
```

### x tea avatar add

Agregar o editar la clave y el valor en la libreta de direcciones


- **Uso**:

```sh
x tea avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de la libreta de direcciones |
| `#2` | valor de la libreta de direcciones |


### x tea avatar get

Obtener el valor del registro de la libreta de direcciones por clave


- **Uso**:

```sh
x tea avatar get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de la libreta de direcciones |
