---
url: /es/mod/jq.md
---
# x jq

jq es una herramienta ligera de procesamiento de JSON desarrollada por Stephen Dolan en 2012.

`x jq` es un módulo de mejora basado en el comando jq, diseñado para mejorar la experiencia del usuario de jq. Las mejoras concretas son las siguientes:
1. Instalación simplificada del comando jq: Si no se encuentra jq en el entorno actual, `x jq` descargará e instalará jq mediante el sistema de paquetes de x-cmd de una forma que no afecta al entorno del usuario.
2. Proporciona el comando `repl`: ofrece una forma interactiva de leer y explorar datos JSON usando fzf.

## Ejemplos

Ejemplo: Extraer el campo name del archivo JSON

```sh
x jq '.name' data.json
```

Ejemplo: Iterar sobre cada elemento del array JSON

```sh
x jq '.items[]' data.json
```

Ejemplo: Activar el modo interactivo para procesar la salida de x ascii

```sh
x ascii --json | x jq r
```

Ejemplo: Activar el modo interactivo para procesar test.json

```sh
x jq r test.json
```

Ejemplo: Crear un nuevo objeto JSON

```sh
x jq -n '{"key":"value"}'
```

Ejemplo: Filtrar usuarios con edad superior a 18

```sh
x jq '.[] | select(.age > 18)' users.json
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x jq open](/es/mod/jq/open.md) | Abrir el sitio web jqplay.org en tu navegador. |
| [x jq repl](/es/mod/jq/repl.md) | Leer y explorar datos JSON con un visor JSON interactivo |
| [x jq --cmd](/es/mod/jq/--cmd.md) | Ejecutar el comando jq directamente |
