---
url: /es/mod/rfc.md
---
# x rfc

Los documentos RFC cubren una amplia gama de protocolos, procedimientos, procesos y conceptos de Internet, y constituyen el conjunto principal de documentos para los estándares y prácticas de Internet.

## Ejemplos

La salida por defecto canalizada es TSV: canalízala directamente a grep/awk/etc

```sh
x rfc ls
```

Generar salida CSV para importarla en Excel/pandas

```sh
x rfc ls --csv
```

Explorar documentos RFC en una TUI interactiva

```sh
x rfc ls --app
```

Ver el contenido del documento RFC 1003

```sh
x rfc txt 1003
```

Buscar csv en el sitio web de RFC

```sh
x rfc : csv
```

Búsqueda asistida por IA del protocolo HTTP

```sh
x rfc :: http protocol
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x rfc ls](/es/mod/rfc/ls.md) | Listar todos los documentos RFC |
| [x rfc txt](/es/mod/rfc/txt.md) | Ver la documentación RFC |
| [x rfc ddgo](/es/mod/rfc/ddgo.md) | Buscar en el sitio web de RFC el contenido especificado |
| [x rfc ddgoai](/es/mod/rfc/ddgoai.md) | Buscar contenido específico en el sitio web de RFC y resumirlo con IA |
