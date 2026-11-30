---
url: /es/mod/hub/cookbook-2.md
---

# ¿Documento terminado? Un enlace para compartir — como un blog

Has terminado una nota o un tutorial en Markdown y quieres compartirlo: antes lo enviabas tal cual y el otro veía texto en crudo sin renderizar, lo que quedaba bastante desordenado. `x hub file share` convierte tu documento en una preciosa página web con índice, resaltado de código y tipografía adaptable, como un blog personal.

No hace falta instalar nada en el lado del lector. Solo tienen que abrir el enlace y leer.

## Inicio rápido

### Paso 1: subir (como público)

```bash
x hub file put --public README.md
```

`--public` hace que el documento sea accesible públicamente. Sin esta opción, los archivos son privados y los enlaces externos no funcionan.

### Paso 2: generar un enlace para compartir

```bash
x hub file share README.md
```

Devuelve una URL accesible públicamente.

### Paso 3: compartir el enlace

Manda el enlace a quien quieras: lo abrirán en el navegador y lo leerán como una entrada de blog.

Los documentos subidos también se pueden gestionar y ver en la web en [hub.x-cmd.com](https://hub.x-cmd.com).

## Preguntas frecuentes

### Q: ¿Qué formatos se admiten?

Los archivos Markdown (`.md`) se muestran de forma nativa con títulos, listas, bloques de código y tablas bien resueltos. Los fragmentos de código reciben resaltado de sintaxis.

### Q: ¿Los enlaces para compartir son permanentes?

Los enlaces son permanentes por defecto. Para definir una caducidad:

```bash
x hub file share --expires 3600 README.md   # caduca en 1 hora
```

### Q: ¿Cuál es la diferencia entre los documentos privados y los públicos?

- **Documentos privados**: solo puede acceder el propietario de la cuenta; los enlaces para compartir no funcionan
- **Documentos públicos** (`--public`): puede verlos cualquiera que tenga el enlace para compartir

### Q: ¿Cómo actualizo un documento compartido?

Vuelve a subirlo con el mismo nombre de archivo: el enlace para compartir se mantiene:

```bash
x hub file put --force --public README.md
```

`--force` sobrescribe el archivo existente.
