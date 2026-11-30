---
url: /es/mod/gl/avatar.md
---
# x gl avatar

Gestión de la libreta de direcciones de usuarios

## Ejemplos

Añadir el usuario &lt;user_id&gt; a la libreta de direcciones de la sesión actual
Usar el usuario &lt;user_id&gt; registrado en la libreta de direcciones &lt;key&gt; para añadirlo como miembro del repositorio


```sh
x gl avatar add <key> <user_id>
x gl repo member add --repo <owner/repo> <key>

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl avatar ls](#x-gl-avatar-ls) | Listar todas las libretas de direcciones del registro de la sesión actual |
| [x gl avatar add](#x-gl-avatar-add) | Añadir o editar la clave y el valor en la libreta de direcciones |
| [x gl avatar get](#x-gl-avatar-get) | Obtener el valor del registro de la libreta de direcciones por clave |


### x gl avatar ls

Listar todas las libretas de direcciones del registro de la sesión actual


- **Uso**:

```sh
x gl avatar ls
```

### x gl avatar add

Añadir o editar la clave y el valor en la libreta de direcciones


- **Uso**:

```sh
x gl avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de la libreta de direcciones |
| `#2` | valor de la libreta de direcciones |


### x gl avatar get

Obtener el valor del registro de la libreta de direcciones por clave


- **Uso**:

```sh
x gl avatar get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de la libreta de direcciones |
