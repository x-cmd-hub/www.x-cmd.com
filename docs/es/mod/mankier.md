---
url: /es/mod/mankier.md
---
# x mankier

Un cliente de línea de comandos para buscar y explorar páginas de manual de ManKier mediante la API de ManKier. Para obtener más información sobre ManKier, visite https://www.mankier.com/about

## Ejemplos

"Ejemplo: explicar el comando tar y sus opciones"

```sh
x mankier explain "tar -czvf"
```

"Ejemplo: explicar las opciones del comando 'jq -cr'"

```sh
x mankier explain jq -cr
```

"Ejemplo: buscar páginas de manual que empiezan por 'ls'"

```sh
x mankier query ls
```

"Ejemplo: buscar páginas de manual de regex con la interfaz interactiva"

```sh
x mankier query --app regex
```

"Ejemplo: obtener la página de manual detallada de jq.1"

```sh
x mankier page jq.1
```

"Ejemplo: buscar nvme en ManKier mediante DDGo"

```sh
x mankier : nvme
```

"Ejemplo: obtener el contenido de la sección NAME de la página de manual de tar"

```sh
x mankier section NAME tar
```

"Ejemplo: obtener todos los enlaces de referencia de la página de manual de tar"

```sh
x mankier ref tar
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mankier explain](/es/mod/mankier/explain.md) | Explicar un comando de shell |
| [x mankier query](/es/mod/mankier/query.md) | Buscar páginas de manual |
| [x mankier page](/es/mod/mankier/page.md) | Obtener detalles de una página de manual |
| [x mankier section](/es/mod/mankier/section.md) | Obtener el contenido de una sección de una página de manual |
| [x mankier ref](/es/mod/mankier/ref.md) | Obtener todas las conexiones desde y hacia una página de manual |
| [x mankier ddgo](/es/mod/mankier/ddgo.md) | Buscar información relevante en el sitio de ManKier usando DuckDuckGo |
