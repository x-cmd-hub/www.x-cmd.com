---
url: /es/mod/nu.md
---
# x nu

nushell es un shell impulsado por Rust que ofrece una interfaz de usuario más moderna y admite capacidades potentes de procesamiento de datos.

Este módulo principalmente proporciona soporte para invocar el conjunto de herramientas x-cmd en nushell; y añade funciones como buscar en el sitio web oficial ( nushell.sh ) , usar sin instalación y generar comandos de nushell con LLM.

## Ejemplos

Modifica el archivo 'env.nu' para introducir el conjunto de herramientas x-cmd (incluidos el comando x, el comando c, @gpt, comando coma, etc.) en el entorno de nushell.

```sh
x nu --setup
```

Busca en el sitio web nushell.sh contenido relacionado con "alias" y muestra los resultados de búsqueda en un formato de tabla interactiva.

```sh
x nu : alias
```

Inicia nushell. Si nushell no está ya instalado localmente, se instalará y usará automáticamente a través del sistema x-cmd pkg (este proceso no afectará tus variables de entorno ni tus dependencias).

```sh
x nu
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x nu setup](#x-nu-setup) | Inyectar x-cmd en el entorno de nushell |
| [x nu ddgo](#x-nu-ddgo) | Buscar información relevante en el sitio web de nushell usando DuckDuckGo |


### x nu setup

Inyectar x-cmd en el entorno de nushell


- **Uso**:

```sh
x nu setup|--setup
```

### x nu ddgo

Buscar información relevante en el sitio web de nushell usando DuckDuckGo


- **Uso**:

```sh
x nu ddgo|: <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenido |
