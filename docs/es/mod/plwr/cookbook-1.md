---
url: /es/mod/plwr/cookbook-1.md
---

# Cómo capturar una página web

Hace poco necesitaba compartir algunos sitios interesantes en redes sociales. Parte de ellos no reconoce bien los enlaces externos. Una imagen también deja ver lo importante de un vistazo y sirve como nota. Por eso buscaba una forma sencilla de exportar una página web como imagen y compartirla.

Abajo van tres situaciones y, en cada una, una forma de convertir una página web en imagen.

## Línea de comandos de x-cmd: `x plwr shot`

Se basa en Playwright.

## La forma más simple -- una extensión del navegador

Si no necesitas procesar por lotes, una extensión del navegador es la opción más simple.

Ahora uso GoFullPage.

Además, una extensión puede seguir las preferencias de tu navegador (un proxy, por ejemplo). En cambio, `x plwr shot` no usa la configuración actual de tu navegador.

Antes de usar cualquier extensión, revisa con cuidado los permisos que pide.

## Otros conversores en línea

Los sitios de abajo tienen anuncios. Cuida también la privacidad.

- [freeconvert](https://www.freeconvert.com/webpage-to-jpg): ajustes avanzados de parámetros
- [i2img](https://www.i2img.com/url-to-image): admite 800px, 1280px y 1440px, y puedes elegir jpeg, png o webp

O busca por tu cuenta:

- En DuckDuckGo, [buscar webpage to picture](https://duckduckgo.com/?q=webpage+to+picture)
- En Bing, [buscar webpage to picture](https://www.bing.com/search?q=webpage+to+picture)

## Otras soluciones que no adopté

No adoptarlas no significa que no sirvan o que sean malas. Solo que aún no las he probado y no he mirado más a fondo la calidad de los proyectos.

Creo que una solución así tiene que representar el HTML de verdad, así que hace falta un marco de navegador habitual y muy usado. Las opciones viejas o poco comunes fallan en los detalles.

Por eso no seguí con CutyCapt, que se basa en Qt WebKit.

https://superuser.com/questions/280552/how-can-i-render-a-website-as-an-image-from-the-shell
