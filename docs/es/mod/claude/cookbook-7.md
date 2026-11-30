---
url: /es/mod/claude/cookbook-7.md
---

# Herramienta de personalización del tema de la barra de estado de Claude Code - x claude stl con más de 70 esquemas de color

Usa el comando `x claude stl` para controlar la barra de estado de la parte inferior de la interfaz de terminal de Claude Code y crear tu propio entorno de desarrollo de Claude Code, personal e inmersivo.

- 📊 Resumen de información: La barra de estado no es solo decoración, es un panel. Puede mostrar el modelo actual, el consumo de tokens, la ruta de trabajo y el estado del contexto en tiempo real, así tienes una vista clara de la información del entorno mientras programas.
- 🎨 Definición de estilo: Libérate de la interfaz por defecto. Al alternar entre varios esquemas de color como el, ice, dracula, etc., integras Claude Code en el esquema de color de tu terminal.
- 🚀 Cambio rápido: No hace falta que edites archivos de configuración aburridos, un solo comando te deja saltar libremente entre distintos diseños y estilos para cada situación.

## Tema por defecto (el)

Si quieres usar el tema por defecto el (Elegant), puedes ejecutar directamente el comando de configuración. Suele ser el método de configuración inicial recomendado.

```bash
x claude stl setup
```

![1](/es/image/mod/claude.5_1.webp)

## Más temas

`x claude stl` admite varios esquemas de color populares. Usa el parámetro `--theme` para indicar el tema que prefieras.

### Tema Ice

Pensado para quienes prefieren una interfaz fresca de tonos fríos.

```bash
x claude stl setup --theme ice
```

![2](/es/image/mod/claude.5_2.webp)

### Tema Dracula

Tema oscuro clásico de alto contraste, adecuado para sesiones largas de programación.

```bash
x claude stl setup --theme dracula
```

![3](/es/image/mod/claude.5_3.webp)

## Preguntas frecuentes (FAQ)

### P1: ¿Qué temas hay disponibles?

`x claude stl` incluye de serie más de 70 esquemas de color cuidadosamente seleccionados, desde los clásicos Solarized y Monokai hasta los estilos modernos de Dracula y Nord. Son suficientes para los gustos estéticos de la mayoría de los desarrolladores.

No hace falta que memorices todos los nombres. Después de escribir `x claude stl setup --theme`, pulsa la tecla TAB para ver y elegir de la lista de todos los temas disponibles.

### P2: ¿Tengo que reiniciar Claude Code después de cambiar de tema?

No. x-cmd busca ofrecer una experiencia de configuración sin interrupciones. Normalmente, en cuanto el comando termina y el cambio de tema se aplica, la configuración surte efecto. No necesitas interrumpir tu flujo de trabajo ni reiniciar Claude Code: el nuevo estilo de la barra de estado aparece de inmediato en la parte inferior de tu terminal.

### P3: ¿Puedo personalizar por completo los colores o el diseño?

Las funciones de personalización del usuario todavía no están disponibles.

El mecanismo actual se basa en cambiar rápidamente entre bibliotecas de temas predefinidas de alta calidad. Si la biblioteca de temas existente no encaja con lo que necesitas, o si te gustaría ver incluido un esquema de color concreto, no dudes en [enviar una incidencia en el repositorio del proyecto](https://github.com/x-cmd/x-cmd) y consideraremos añadir soporte en próximas actualizaciones.
