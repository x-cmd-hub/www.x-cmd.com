---
url: /es/mod/gtb.md
---
# x gtb

Buscar y explorar libros en el Proyecto Gutenberg. Para obtener información sobre el Proyecto Gutenberg, visite https://www.gutenberg.org/

## Ejemplos

Ejemplo: Listar todos los libros disponibles

```sh
x gtb
```

Ejemplo: Buscar libros de Dumas

```sh
x gtb search Dumas
```

Ejemplo: Buscar Shakespeare con UI interactiva

```sh
x gtb search Shakespeare --app
```

Ejemplo: Explorar interactivamente el libro con ID 100

```sh
x gtb show 100
```

Ejemplo: Obtener el texto original del libro con ID 100

```sh
x gtb txt 100
```

Ejemplo: Abrir el libro con ID 100 en el navegador

```sh
x gtb open 100
```

Ejemplo: Buscar dumas vía DDGo

```sh
x gtb : dumas
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gtb search](/es/mod/gtb/search.md) | Buscar libros que cumplan ciertos criterios |
| [x gtb meta](/es/mod/gtb/meta.md) | Obtener las ubicaciones de los datos de libros y listar todos los libros |
| [x gtb ddgo](/es/mod/gtb/ddgo.md) | Buscar información con DuckDuckGo |
| [x gtb txt](/es/mod/gtb/txt.md) | Obtener el texto original del libro |
| [x gtb show](/es/mod/gtb/show.md) | Explorar interactivamente el contenido del libro |
| [x gtb open](/es/mod/gtb/open.md) | Abrir el resultado de búsqueda en el navegador predeterminado |
