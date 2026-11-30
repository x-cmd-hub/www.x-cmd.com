---
url: /es/mod/env/cookbook-2.md
---

# x env (2) - Gestión y actualización de herramientas de software

## Actualizar el software instalado

`x env` simplifica la gestión de software. Si necesitas actualizar las herramientas de software instaladas para acceder a nuevas funciones o corregir problemas conocidos, usa el comando `x env upgrade`.

Por ejemplo, para actualizar `deno`:

```sh
x env upgrade deno
x env upgrade deno=v2.2.2
```

<!-- [image] Salida de x env upgrade -->
![x env upgrade](/es/image/mod/env.2_1.webp)

## Ver las herramientas de software activadas globalmente

Para ver cómodamente las herramientas de software instaladas con `x env use`, `x env ls` ofrece una app interactiva por defecto en entornos interactivos.

```sh
x env ls
```

<!-- [image] App interactiva de x env ls -->
![x env ls 1](/es/image/mod/env.2_2.webp)
<!-- [image] Menú de atajos del siguiente paso de x env ls -->
![x env ls 2](/es/image/mod/env.2_3.webp)

- Dentro de la app interactiva:
    - **Búsqueda en tiempo real:** escribe palabras clave en el campo de entrada para encontrar rápido una herramienta concreta.
    - **Menú de atajos:** tras elegir una herramienta de software, pulsa Enter para ver una serie de opciones, como actualizar o eliminar el software.

Si prefieres una vista de lista simple, usa esto:

```sh
x env ls | cat
```

<!-- [image] Vista de lista de x env ls -->
![x env ls 3](/es/image/mod/env.2_4.webp)

Esto imprime una lista línea a línea, lo que te ayuda a entender de un vistazo qué herramientas de software están activadas en el entorno global.

## Listar todas las herramientas de software instaladas

Para ver todas las herramientas de software instaladas, estén o no activadas globalmente, usa la opción `-i`:

```sh
x env ls -i
```

---
[Más] Para más información sobre el módulo env, visita el sitio web de x-cmd: x-cmd.com/mod/env
