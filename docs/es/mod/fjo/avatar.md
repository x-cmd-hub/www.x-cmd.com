---
url: /es/mod/fjo/avatar.md
---
# x fjo avatar

Gestión de la libreta de direcciones del usuario

## Ejemplos

Añadir el usuario &lt;user_path&gt; a la libreta de direcciones de la sesión actual

```sh
x fjo avatar add <key> <user_path>
```

Usar &lt;key&gt; registrado en la libreta de direcciones &lt;user_path&gt; para añadir al usuario como colaborador del repositorio

```sh
x fjo repo collaborator add --repo <owner_repo> <key>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x fjo avatar ls](#x-fjo-avatar-ls) | Listar todas las librets de direcciones del registro de la sesión actual |
| [x fjo avatar add](#x-fjo-avatar-add) | Agregar o editar la clave y el valor en la libreta de direcciones |
| [x fjo avatar get](#x-fjo-avatar-get) | Obtener el valor del registro de la libreta de direcciones por clave |


### x fjo avatar ls

Listar todas las librets de direcciones del registro de la sesión actual


- **Uso**:

```sh
x fjo avatar ls
```

### x fjo avatar add

Agregar o editar la clave y el valor en la libreta de direcciones


- **Uso**:

```sh
x fjo avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de la libreta de direcciones |
| `#2` | valor de la libreta de direcciones |


### x fjo avatar get

Obtener el valor del registro de la libreta de direcciones por clave


- **Uso**:

```sh
x fjo avatar get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de la libreta de direcciones |
