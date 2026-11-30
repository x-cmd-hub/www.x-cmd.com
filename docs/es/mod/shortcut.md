---
url: /es/mod/shortcut.md
---
# x shortcut

Configuración única, efecto permanente. Compatible con ash, bash, csh, dash, elvish, fish, nu, xonsh y más.

Defina nombres cortos que sustituyan a comandos largos, como `xd` para `x docker` o `ll` para `ls -lah`.


::: tip
- Los atajos se guardan en un archivo de configuración YAML y se compilan a código específico del shell
- Use `x shortcut set --x-cmd <cmd>` para crear atajos integrados con x-cmd
- Use `x shortcut compile <shell>` para generar código de alias específico del shell
- Use `x shortcut ls` para ver todos los atajos
:::


## Ejemplos

Establecer xd como atajo para x docker

```sh
x shortcut set --x-cmd docker xd
```

Establecer ll como atajo para ls -lah

```sh
x shortcut set --cmd 'ls -lah' ll
```

Listar todos los atajos

```sh
x shortcut ls
```

Ver la configuración en formato legible por personas

```sh
x shortcut get --format human <name>
```

Eliminar el atajo mac

```sh
x shortcut unset mac
```

Habilitar el atajo mac

```sh
x shortcut enable mac
```

Deshabilitar el atajo mac

```sh
x shortcut disable mac
```

Renombrar el atajo m a mcli

```sh
x shortcut rename m mcli
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shortcut set](/es/mod/shortcut/set.md) | Establezca el nombre del atajo y la cadena de comando de destino |
| [x shortcut unset](/es/mod/shortcut/unset.md) | Eliminar un atajo |
| [x shortcut get](/es/mod/shortcut/get.md) | Obtener el contenido de la configuración de atajos |
| [x shortcut cat](/es/mod/shortcut/cat.md) | Ver el contenido del archivo de configuración de atajos |
| [x shortcut init](/es/mod/shortcut/init.md) | Inicializar los atajos disponibles para el entorno actual |
| [x shortcut ls](/es/mod/shortcut/ls.md) | Listar todos los atajos |
| [x shortcut rename](/es/mod/shortcut/rename.md) | Renombrar un atajo |
| [x shortcut disable](/es/mod/shortcut/disable.md) | Deshabilitar los atajos |
| [x shortcut enable](/es/mod/shortcut/enable.md) | Habilitar los atajos |
| [x shortcut compile](/es/mod/shortcut/compile.md) | Compilar la configuración de atajos en archivos de código específicos del shell |
| [x shortcut default](/es/mod/shortcut/default.md) | Restablecer para usar el archivo de configuración de atajos predeterminado |
| [x shortcut default_merge](/es/mod/shortcut/default_merge.md) | Combinar con el archivo de configuración de atajos predeterminado |
