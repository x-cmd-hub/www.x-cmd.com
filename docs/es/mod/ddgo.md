---
url: /es/mod/ddgo.md
---
# x ddgo

CLI del motor de búsqueda de Internet DuckDuckGo

## Ejemplos

Ejemplo: buscar información sobre bash

```sh
x ddgo bash
```

Ejemplo: obtener los 10 mejores resultados de búsqueda de bash

```sh
x ddgo --top 10 bash
```

Ejemplo: resultados de búsqueda de bash resumidos por IA

```sh
x ddgo --ai bash
```

Ejemplo: buscar jq en x-cmd.com y generar JSON

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

Ejemplo: obtener 5 resultados del tutorial de python

```sh
x ddgo dump --top 5 python tutorial
```

Ejemplo: ver los resultados de búsqueda en una UI interactiva

```sh
x ddgo dump --app linux commands
```
## Introducción



El módulo ddgo es una herramienta CLI para el motor de búsqueda de internet DuckDuckGo

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ddgo dump](/es/mod/ddgo/dump.md) | Buscar y ver resultados |
| [x ddgo --ai](/es/mod/ddgo/--ai.md) | Usar IA para clasificar las respuestas más relevantes y resumir el contenido correspondiente |
| [x ddgo init](/es/mod/ddgo/init.md) | Inicializar la configuración del proxy en modo interactivo |
| [x ddgo --cfg](/es/mod/ddgo/--cfg.md) | Gestionar el proxy |
