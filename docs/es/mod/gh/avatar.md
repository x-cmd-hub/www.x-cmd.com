---
url: /es/mod/gh/avatar.md
---
# x gh avatar

gestión de la libreta de direcciones de usuarios

## Ejemplos

Añadir el usuario &lt;user_path&gt; a la libreta de direcciones de la sesión actual
Usar &lt;key&gt; registrado en la libreta de direcciones &lt;user_path&gt; para añadir al usuario como colaborador del repositorio


```sh
x gh avatar add <key> <user_path>
x gh repo collaborator add --repo <owner_repo> <key>

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh avatar ls](#x-gh-avatar-ls) | Listar todas las libretas de direcciones registradas en la sesión actual |
| [x gh avatar add](#x-gh-avatar-add) | Añadir o modificar la clave y el valor en la libreta de direcciones |
| [x gh avatar get](#x-gh-avatar-get) | Obtener el valor del registro de la libreta de direcciones por clave |


### x gh avatar ls

Listar todas las libretas de direcciones registradas en la sesión actual


- **Uso**:

```sh
x gh avatar ls
```

### x gh avatar add

Añadir o modificar la clave y el valor en la libreta de direcciones


- **Uso**:

```sh
x gh avatar add|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de la libreta de direcciones |
| `#2` | valor de la libreta de direcciones |


### x gh avatar get

Obtener el valor del registro de la libreta de direcciones por clave


- **Uso**:

```sh
x gh avatar get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | clave de la libreta de direcciones |
