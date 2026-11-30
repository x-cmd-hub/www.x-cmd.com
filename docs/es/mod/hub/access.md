---
url: /es/mod/hub/access.md
---
# x hub access

Control de acceso — establecer archivos como públicos o conceder acceso a usuarios específicos

## Ejemplos

Hacer accesible públicamente un archivo en la nube

```sh
x hub access set --public <path>
```

Conceder a un usuario acceso al archivo en la nube

```sh
x hub access set --user <username> <path>
```

Conceder acceso al archivo en la nube a varios usuarios (separados por comas)

```sh
x hub access set --user <user1>,<user2>,<user3> <path>
```

Eliminar todo el acceso al archivo de los no propietarios

```sh
x hub access unset <path>
```

Revocar el acceso de un usuario específico

```sh
x hub access unset --user <username> <path>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hub access set](#x-hub-access-set) | Establecer permisos de acceso al archivo (público o usuarios específicos) |
| [x hub access unset](#x-hub-access-unset) | Revocar el acceso; sin --user se eliminan todos los no propietarios, con --user usuarios específicos |


### x hub access set

Establecer permisos de acceso al archivo (público o usuarios específicos)


- **Uso**:

```sh
x hub access set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo en la nube |


### x hub access unset

Revocar el acceso; sin --user se eliminan todos los no propietarios, con --user usuarios específicos


- **Uso**:

```sh
x hub access unset <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` |  |
