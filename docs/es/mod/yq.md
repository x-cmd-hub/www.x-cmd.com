---
url: /es/mod/yq.md
---
# x yq

yq (YAML Query) es un procesador ligero para YAML, JSON y XML, utilizado principalmente para consultar y extraer datos YAML.

`x yq` es un módulo de mejora basado en el comando yq, diseñado para mejorar la experiencia del usuario con yq. Las mejoras concretas son las siguientes:
1. Instalación simplificada del comando yq: Si no se encuentra yq en el entorno actual, `x yq` descargará e instalará yq mediante el sistema de paquetes de x-cmd de una forma que no afecta el entorno del usuario.
2. Proporciona el comando `repl`: ofrece una forma interactiva de leer y explorar datos YAML mediante fzf.

## Ejemplos

Activar el modo interactivo para procesar los resultados del comando `x ascii --yml`

```sh
x ascii --yml | x yq r
```

Activar el modo interactivo para procesar test.yml

```sh
x yq r test.yml
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x yq repl](/es/mod/yq/repl.md) | Leer y explorar datos YAML con un visor YAML interactivo |
| [x yq --cmd](/es/mod/yq/--cmd.md) | Ejecutar el comando yq directamente |
