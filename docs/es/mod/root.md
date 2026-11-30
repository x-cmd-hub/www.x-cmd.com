---
url: /es/mod/root.md
---
# x root

Gestión del directorio raíz de x-cmd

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

Listar todas las variables clave de x-cmd y sus rutas de directorio correspondientes

```sh
x root
```

Activar el enlace dotconfig y mover la configuración a ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x root ls](/es/mod/root/ls.md) | Listar todas las variables clave de x-cmd y sus rutas de directorio correspondientes |
| [x root repoint](/es/mod/root/repoint.md) | Administrar a dónde apunta realmente el directorio raíz de x-cmd (`___X_CMD_ROOT`) — reubicar la carpeta de instancia raíz en otro lugar, dejando un enlace simbólico en la ubicación original |
| [x root dotconfig](/es/mod/root/dotconfig.md) | Mapear la configuración de módulos de x-cmd a ~/.config para facilitar la sincronización global con herramientas como chezmoi |
