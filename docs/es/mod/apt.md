---
url: /es/mod/apt.md
---
# x apt

Herramienta de mejora del comando apt de Debian/Ubuntu.

Proporciona interfaz interactiva, gestión de espejos, configuración de proxy, análisis de vulnerabilidades y más.

Envuelve los comandos que requieren privilegios de sudo para garantizar el formato unificado `x apt <subcmd>`.

## Ejemplos

Usar la aplicación interactiva para buscar todos los paquetes disponibles

```sh
x apt
```

Establecer la fuente del espejo de apt en el espejo de la Universidad de Tsinghua (TUNA)

```sh
x apt mirror set tuna
```

Listar las fuentes de espejo disponibles

```sh
x apt mirror ls
```

Instalar curl usando apt

```sh
x apt install curl
```

Usar OSV-Scanner para comprobar vulnerabilidades existentes en las dependencias de los paquetes de software instalados

```sh
x apt osv
```

Actualizar la lista de paquetes disponibles

```sh
x apt update
```

## Uso

```sh
x apt [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | extiende los subcomandos u opciones de `apt` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x apt osv](/es/mod/apt/osv.md) | Usar OSV-Scanner para comprobar vulnerabilidades existentes en las dependencias de los paquetes de software instalados |
| [x apt mirror](/es/mod/apt/mirror.md) | Configurar el espejo de apt para Debian/Ubuntu |
| [x apt proxy](/es/mod/apt/proxy.md) | Mostrar o cambiar el proxy actual usado por apt |
| [x apt fz](/es/mod/apt/fz.md) | Usar fzf como interfaz interactiva para seleccionar las aplicaciones que desea instalar |
| [x apt install](/es/mod/apt/install.md) | Instalar software o aplicaciones |
| [x apt ls](/es/mod/apt/ls.md) | Listar el software instalado |
| [x apt la](/es/mod/apt/la.md) | Listar el software instalable, equivalente a `x apt ls -A` |
