---
url: /es/mod/root/repoint.md
---
# x root repoint

Administrar a dónde apunta realmente el directorio raíz de x-cmd (`___X_CMD_ROOT`) — reubicar la carpeta de instancia raíz en otro lugar, dejando un enlace simbólico en la ubicación original

## Ejemplos

Mostrar la ruta real a la que apunta el directorio raíz de x-cmd

```sh
x root repoint
```

Reubicar la carpeta de instancia raíz en ~/disk2/x-cmd-root; la ruta original ___X_CMD_ROOT permanece como enlace simbólico que apunta a ella

```sh
x root repoint apply ~/disk2/x-cmd-root
```

Deshacer el repoint, moviendo la carpeta de instancia raíz de vuelta a la ruta por defecto

```sh
x root repoint revoke
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x root repoint current](#x-root-repoint-current) | Mostrar la ruta real a la que apunta el directorio raíz de x-cmd (la ruta verdadera tras resolver los enlaces simbólicos) |
| [x root repoint apply](#x-root-repoint-apply) | Mover la carpeta de instancia raíz de x-cmd a la ruta de destino y hacer que `___X_CMD_ROOT` apunte a ella mediante un enlace simbólico (la ruta de destino no debe existir) |
| [x root repoint revoke](#x-root-repoint-revoke) | Deshacer el repoint — mover la carpeta de instancia raíz de vuelta a la ruta por defecto `___X_CMD_ROOT` y eliminar el enlace simbólico |


### x root repoint current

Mostrar la ruta real a la que apunta el directorio raíz de x-cmd (la ruta verdadera tras resolver los enlaces simbólicos)


- **Uso**:

```sh
x root repoint current
```

### x root repoint apply

Mover la carpeta de instancia raíz de x-cmd a la ruta de destino y hacer que `___X_CMD_ROOT` apunte a ella mediante un enlace simbólico (la ruta de destino no debe existir)


- **Ejemplos**:

Ruta de la carpeta de destino (no debe existir; se crea automáticamente durante el movimiento)

```sh
x root repoint apply ~/disk2/x-cmd-root
```

- **Uso**:

```sh
x root repoint apply <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Mover la carpeta de instancia raíz a ~/disk2/x-cmd-root; `___X_CMD_ROOT` pasa a ser un enlace simbólico que apunta a ella |


### x root repoint revoke

Deshacer el repoint — mover la carpeta de instancia raíz de vuelta a la ruta por defecto `___X_CMD_ROOT` y eliminar el enlace simbólico


- **Ejemplos**:

Mover de vuelta a la ruta por defecto, restaurando `___X_CMD_ROOT` como una carpeta real

```sh
x root repoint revoke
```

- **Uso**:

```sh
x root repoint revoke
```