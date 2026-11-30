---
url: /es/mod/hub/cookbook-4.md
---

# x-cmd hub

Sube cualquier cosa y obtén un enlace directo en segundos. Funciona por Web, CLI y API, y se puede desplegar en tu propia cuenta de Cloudflare con un clic.

## El eslabón que falta en el flujo de trabajo del desarrollador

> **Entre el "archivo permanente" de Git y el "almacenamiento masivo" de S3 hay una brecha que nadie mira.**
>
> El código fuente y las imágenes de contenedor se guardan en perfecto orden, mientras que el contenido "efímero" — artefactos de compilación, informes de pruebas, paquetes de demo desechables — se queda sin hogar.
>
> El statu quo está lleno de concesiones: montar políticas IAM de S3 solo para compartir un log de 10KB es **sobreingeniería**; hacer commit de las salidas de compilación en Git es un **desastre operativo**; y depender de unidades de nube personales o herramientas de IM es un **callejón sin salida para la automatización**.
>
> **x-cmd hub rellena este hueco.** Es un espacio de distribución instantáneo pensado para desarrolladores, que combina la fiabilidad del almacenamiento en la nube con la velocidad de una CLI local.

## Cuatro escenarios clave: de "suficiente" a "profesional"

::::ul
:::li 01. Entrega: mantén el nivel profesional y sáltate la "fricción de la descarga"
**El problema:** enviar un paquete a un cliente. Los adjuntos de correo son demasiado grandes, y los enlaces de unidades de nube de terceros reciben al destinatario con muros de anuncios, banners de cookies o incluso un login forzado.

**La solución:** `x hub put app.zip --public`. Lo que entregas al cliente es un enlace directo limpio **en tu propio dominio** — sin adornos, descarga con un clic. Admite protección por contraseña y caducidad automática, así el proceso de entrega queda realmente profesional.
:::

:::li 02. Demos: muestra, no solo envíes
**El problema:** enviar el ZIP de un proyecto obliga al receptor a pasar por "descargar → descomprimir → buscar el archivo de entrada → previsualizar en local". Cada paso extra te cuesta un 20 % de la entrega de valor.

**La solución:** sube el ZIP y se convierte al instante en un sitio estático vivo. x-cmd hub lo extrae automáticamente y detecta `index.html`. Un clic en el enlace y el receptor ve una página que funciona — el camino más corto del prototipo a la demo.
:::

:::li 03. Colaboración: haz que Markdown de verdad sirva para "leer"
**El problema:** mandar archivos `.md` por correo o Slack significa que el receptor ve o bien una sopa de marcado en crudo o tiene que descargar el archivo y abrirlo en un editor específico.

**La solución:** sube la nota y se renderiza al instante como una página cuidada de solo lectura, con diagramas Mermaid y reescritura de enlaces relativos. Lo que se comparte es un **documento ligero, navegable e interactivo**, no un bloque de texto en bruto.
:::

:::li 04. Monitorización: haz que la salida de la automatización sea "observable"
**El problema:** los informes de pruebas y los resultados de cobertura HTML de las ejecuciones CI/CD suelen quedarse en la máquina de compilación. Echales un vistazo rápido ya significa averiguar cómo sacarlos de ahí.

**La solución:** añade un `x hub put` al final del script. Los informes se suben automáticamente con un enlace permanente, y la consola web muestra los registros de acceso en tiempo real — si alguien miró de verdad y cuántas veces — cerrando el ciclo de feedback de verdad.
:::
::::

## Dos motores: eficiencia y control

::::ul
:::li 💻 La perspectiva del terminal (la eficiencia)
`x-cmd hub` está profundamente integrado en el toolkit de `x-cmd` y ofrece una experiencia de uso rápida:

```bash
# Consigue un enlace para compartir en segundos
$ x hub share --file <file_path>

# Sube un archivo desde el cliente
$ x hub put <file_path>

# Lee un archivo de texto remoto directamente, sin descargarlo
$ x hub cat path/to/log.txt
```
:::

:::li 🌐 La perspectiva web (el plano de control)
Una consola gráfica intuitiva ofrece una visión global de tus activos en la nube:

- **Panel de activos**: gestiona en una sola pantalla todos los archivos subidos, en lugar de buscar URLs en el historial del terminal
- **Vista previa del contenido**: previsualiza el Markdown renderizado en línea
- **Estadísticas de tráfico**: información en tiempo real sobre clics y consumo de ancho de banda por enlace
:::
::::

## Hoja de ruta: hacia un repositorio impulsado por IA

No se trata solo de almacenamiento — el plan es inyectar IA en cada byte del flujo de trabajo del desarrollador:

- [ ] **Búsqueda semántica con IA**: pregunta en lenguaje natural — "busca el informe de pruebas de la semana pasada del módulo de pagos" — y la IA localiza el contenido
- [ ] **Edición online con IA**: pule, resume o traduce Markdown y código directamente en la interfaz web
- [ ] **Motor de resaltado de código**: previsualización nativa para todos los lenguajes de programación habituales, no solo Markdown

## Tus datos se quedan en tu infraestructura

Construido sobre Cloudflare Workers + R2 + D1. Despliega directamente a tu cuenta de CF y usa tu propio dominio. **Coste cero de operación de servidores, control total sobre tus datos.**

[Empezar](https://hub.x-cmd.com) | [Ver en GitHub](https://github.com/x-cmd-hub/x-hub)
