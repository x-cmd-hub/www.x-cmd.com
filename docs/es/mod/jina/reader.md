---
url: /es/mod/jina/reader.md
---
# x jina reader

Obtener datos del sitio web

## Ejemplos

Recuperar el contenido del sitio web x-cmd, devuelto en formato Markdown

```sh
x jina reader https://x-cmd.com
```

Recuperar el contenido del sitio web x-cmd, devuelto en formato HTML

```sh
x jina reader --html https://x-cmd.com
```

Recuperar el contenido del sitio web x-cmd sin usar la caché local ni del servidor

```sh
x jina reader --nocache https://x-cmd.com
```

## Uso

```sh
x jina reader|r [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | URL del sitio web |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--html` | Mostrar los resultados en formato html |
| `--txt` | Mostrar los resultados en formato txt |
| `--md` | Mostrar los resultados en formato markdown |
| `--nocache` | Sin usar la caché local ni la del servidor |
| `--screenshot` | Mostrar la captura de pantalla |
| `--imagecaption` | Describir el contenido de las imágenes del sitio web |
