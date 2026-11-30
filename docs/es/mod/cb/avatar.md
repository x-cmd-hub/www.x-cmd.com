---
url: /es/mod/cb/avatar.md
---
# x cb avatar

Gestión de la libreta de direcciones de usuarios

## Ejemplos

Añadir el usuario &lt;user_path&gt; a la libreta de direcciones de la sesión actual

```sh
x cb avatar add <key> <user_path>
```

Usar &lt;key&gt; para añadir como colaborador del repositorio al usuario registrado en la libreta de direcciones como &lt;user_path&gt;

```sh
x cb repo collaborator add --repo <owner_repo> <key>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cb avatar ls](#x-cb-avatar-ls) | Listar todas las librets de direcciones del registro de la sesión actual |
| [x cb avatar add](#x-cb-avatar-add) | Agregar o editar la clave y el valor en la libreta de direcciones |
| [x cb avatar get](#x-cb-avatar-get) | Obtener el valor del registro de la libreta de direcciones por clave |


### x cb avatar ls

Listar todas las librets de direcciones del registro de la sesión actual


- **Uso**:

```sh
x cb avatar ls
```

### x cb avatar add

Agregar o editar la clave y el valor en la libreta de direcciones


- **Uso**:

```sh
x cb avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de la libreta de direcciones |
| `#2` | valor de la libreta de direcciones |


### x cb avatar get

Obtener el valor del registro de la libreta de direcciones por clave


- **Uso**:

```sh
x cb avatar get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de la libreta de direcciones |
