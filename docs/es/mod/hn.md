---
url: /es/mod/hn.md
---
# x hn

Explorar Hacker News en la línea de comandos, por defecto muestra las publicaciones principales. Puedes abrir enlaces de HN y de artículos con o y u

## Ejemplos

Ejemplo: Ver las publicaciones principales de HN

```sh
x hn
```

Ejemplo: Ver las publicaciones nuevas de HN

```sh
x hn new
```

Ejemplo: Ver las mejores publicaciones de HN

```sh
x hn best
```

Ejemplo: Ver las publicaciones de preguntas de HN

```sh
x hn ask
```

Ejemplo: Ver las publicaciones de show de HN

```sh
x hn show
```

Ejemplo: Ver las publicaciones de empleo de HN

```sh
x hn job
```

Ejemplo: Buscar nodejs en Hacker News

```sh
x hn : nodejs
```

Ejemplo: Búsqueda asistida por IA para llama3

```sh
x hn :: llama3
```

Ejemplo: Ver la publicación con ID 12345

```sh
x hn item 12345
```

Ejemplo: Ver el perfil del usuario dang

```sh
x hn user dang
```

Ejemplo: Calcular el índice h del usuario dang

```sh
x hn hi dang
```

Ejemplo: Ver las publicaciones principales 11-20 en formato JSON

```sh
x hn top --json 11,20
```

Ejemplo: Ver las mejores publicaciones en modo de vista previa

```sh
x hn best --preview
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hn new](/es/mod/hn/new.md) | Mostrar las publicaciones nuevas de HN |
| [x hn top](/es/mod/hn/top.md) | Mostrar las publicaciones principales de HN |
| [x hn best](/es/mod/hn/best.md) | Mostrar las mejores publicaciones de HN |
| [x hn ask](/es/mod/hn/ask.md) | Mostrar las publicaciones de preguntas de HN |
| [x hn show](/es/mod/hn/show.md) | Mostrar las publicaciones de show de HN |
| [x hn job](/es/mod/hn/job.md) | Mostrar las publicaciones de empleo de HN |
| [x hn item](/es/mod/hn/item.md) | Ver el contenido de la publicación especificada |
| [x hn user](/es/mod/hn/user.md) | Ver la información de datos del usuario |
| [x hn hi](/es/mod/hn/hi.md) | Calcular el índice h del usuario |
| [x hn init](/es/mod/hn/init.md) | Inicializar la configuración en modo interactivo |
| [x hn cfg](/es/mod/hn/cfg.md) | Gestionar elementos de configuración como el tiempo de almacenamiento de datos, la ubicación de los datos y el proxy, etc |
| [x hn cur](/es/mod/hn/cur.md) | Gestión de valores por defecto de la sesión actual |
| [x hn ddgo](/es/mod/hn/ddgo.md) | Buscar información en el sitio web de Hacker News usando DuckDuckGo |
| [x hn ddgoai](/es/mod/hn/ddgoai.md) | Buscar información en el sitio web de Hacker News usando DuckDuckGo e IA |
