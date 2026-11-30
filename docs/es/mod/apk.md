---
url: /es/mod/apk.md
---
# x apk

Herramienta de mejora del comando Alpine Package Keeper (apk).

Proporciona interfaz interactiva, gestión de espejos, configuración de proxy, análisis de vulnerabilidades y más.

## Ejemplos

Usar la aplicación interactiva para buscar todos los paquetes disponibles

```sh
x apk
```

Establecer la fuente de espejos de apk en el espejo de la Universidad Tsinghua (TUNA)

```sh
x apk mirror set tuna
```

Listar las fuentes de espejos disponibles

```sh
x apk mirror ls
```

Instalar curl usando apk

```sh
x apk install curl
```

Usar OSV-Scanner para comprobar vulnerabilidades existentes en las dependencias de paquetes de software instalados

```sh
x apk osv
```

Actualizar la lista de paquetes disponibles

```sh
x apk update
```

## Uso

```sh
x apk [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | extiende los subcomandos u opciones de `apk` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x apk osv](/es/mod/apk/osv.md) | Usar OSV-Scanner para comprobar vulnerabilidades existentes en las dependencias de paquetes de software instalados |
| [x apk mirror](/es/mod/apk/mirror.md) | Configurar el espejo de apk para debian/ubuntu |
| [x apk proxy](/es/mod/apk/proxy.md) | Mostrar o cambiar el proxy actual utilizado por apk |
| [x apk install](/es/mod/apk/install.md) | Instalar herramientas de software (en un entorno interactivo se usa la APP interactiva por defecto) |
| [x apk fz](/es/mod/apk/fz.md) | Usar fzf como interfaz interactiva para seleccionar las aplicaciones que quieres instalar |
| [x apk ls](/es/mod/apk/ls.md) | Listar el software instalado |
| [x apk la](/es/mod/apk/la.md) | Listar el software instalable |
