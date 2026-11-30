---
url: /es/mod/asdf/cookbook-1.md
---

# x asdf - Domina entornos multiversión sin esfuerzo

Si te apasiona la CLI, ¿alguna vez has sufrido al gestionar distintas versiones de lenguajes y herramientas entre proyectos? Ruby, Node.js, Python, Java... Cada proyecto puede tener sus propios requisitos de versión. Cambiar y configurar a mano no solo es tedioso, también propaga errores. Con `x asdf`, ¡todo eso se vuelve sencillo!

`asdf` es, de por sí, un gestor de versiones potente y extensible, y el módulo `asdf` de x-cmd lo construye con cuidado y con algunas mejoras, para ofrecerte una experiencia de línea de comandos más fluida e intuitiva. Di adiós a los comandos interminables y a la configuración compleja. ¡Deja que `x asdf` sea tu ayudante para gestionar tus entornos de desarrollo!

<Terminal demo="/mod/asdf.cn.json" size="large" />

## Exploración interactiva: tu gestor de software personal

La primera vez que ejecutas `x asdf`, se comporta como un gestor de software inteligente. Si `asdf` todavía no está instalado en tu sistema, `x-cmd` te preguntará y lo descargará e instalará automáticamente por ti.

```sh
x asdf
```

::: tip
Si solo quieres trastear las funciones de `x asdf`, basta con ejecutar `x asdf` para abrir la interfaz interactiva
:::

Cuando todo está listo, `x asdf` te muestra una interfaz interactiva limpia. Ahí puedes recorrer con comodidad todo el software que soporta `asdf` y usar la búsqueda difusa para localizar rápido la herramienta que necesitas. Si quieres instalar el último Node.js o una versión concreta de Python, solo selecciónala con las flechas y pulsa Enter. `x asdf` se encarga de la instalación y la configuración posteriores.

![x asdf](/es/image/mod/asdf.1_1.webp)

Esta interfaz interactiva te libera de memorizar nombres de plugins y números de versión: gestiona tus herramientas de desarrollo con la misma facilidad con la que recorres una tienda de apps.

## Todo listo con un clic: instalación y cambio sin esfuerzo

¿Cansado de los pasos sueltos `plugin add`, `install`, `global`? ¡El comando `use` de `x asdf` los combina en uno! ¿Quieres instalar y usar globalmente la última versión de `nodejs` en tu sistema? Con una sola línea:

```sh
x asdf use nodejs
```

`x asdf` se encarga de todo automáticamente:

1.  Añade el plugin `nodejs` para `asdf`.
2.  Instala la última versión estable de `nodejs`.
3.  Define la versión recién instalada como la predeterminada global.

::: tip
También puedes indicar un número de versión, por ejemplo `x asdf use nodejs 18.17.0`
:::

El proceso completo fluye con fluidez, así que puedes concentrarte en el código y no en los detalles de la configuración del entorno.

## Limpieza: desinstalar es igual de sencillo

Cuando una herramienta o una versión ya no hacen falta, la limpieza puede ser igual de sencilla. `x asdf` ofrece el comando `unuse`, que te permite desinstalar con un clic el software indicado y su plugin de `asdf`. Por ejemplo, para desinstalar el `nodejs` que instalaste antes:

```sh
x asdf unuse nodejs
```

`x asdf` elimina limpiamente todas las versiones instaladas de `nodejs` y borra la información del plugin de `asdf` relacionada. Mantener tu entorno de desarrollo limpio y ordenado nunca fue tan fácil.

## Control preciso: activar y desactivar

`asdf` gestiona distintas versiones de los ejecutables mediante el directorio `shims` y las variables de entorno. `x asdf` activa `asdf` por ti la primera vez que lo usas, lo que significa que el sistema priorizará las versiones instaladas por `asdf`.

Pero a veces puede que quieras desactivar temporalmente la gestión de `asdf` y usar las versiones que traiga el sistema o que hayas instalado por otra vía. Para eso viene bien el parámetro `--deactivate`:

```sh
x asdf --deactivate
```

Tras ejecutarlo, la ruta `shims` de `asdf` se elimina de la variable de entorno `PATH`. El software instalado por `asdf` deja de estar disponible directamente en la sesión de terminal actual (a menos que indiques la ruta completa). Así tienes un control del entorno más flexible. Cuando vuelvas a necesitar `asdf`, ejecuta `x asdf --activate`.

---

`x asdf` es mucho más que un simple envoltorio de `asdf`. Con su interfaz interactiva inteligente y los comandos `use` / `unuse`, simplifica en gran medida la complejidad de gestionar entornos multiversión. Tanto si llevas tiempo programando como si acabas de acercarte a la línea de comandos, `x asdf` te ayuda a gestionar tus herramientas de desarrollo de forma más eficiente y elegante. Abre tu terminal, escribe `x asdf` y empieza ahora tu viaje de desarrollo eficiente.
