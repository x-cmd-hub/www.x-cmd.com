---
url: /es/mod/starship.md
---
# x starship

Starship es un prompt minimalista, Extremely rápido e infinitamente personalizable para cualquier shell!

Para una guía detallada sobre cómo empezar, consulta la documentación en https://starship.rs



El módulo starship es un módulo mejorado diseñado para Starship, que permite a los usuarios cambiar de tema con una sola orden.

Este módulo también incluye una función de vista previa que permite previsualizar los distintos temas directamente en la línea de órdenes, simplificando el proceso de seleccionar y cambiar de tema.


::: tip
La función try/untry de este módulo solo es compatible con entornos bash y zsh.
:::

::: tip
Usar el tema del módulo starship sobrescribirá la variable STARSHIP_CONFIG del entorno actual
:::


## Ejemplos

Invocar la orden `x starship fz` para previsualizar interactivamente el tema de starship

```sh
x starship
```

Usar el tema 'gruvbox-rainbow' globalmente

```sh
x starship use gruvbox-rainbow
```

Usar globalmente un tema con configuración personalizada

```sh
x starship use path/to/custom.toml
```

Dejar de usar globalmente el tema

```sh
x starship unuse
```

Intentar usar el tema 'pastel-powerline' en este Shell actual

```sh
x starship try pastel-powerline
```

Ver la configuración del tema que se usa actualmente

```sh
x starship current
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x starship ls](/es/mod/starship/ls.md) | Listar todos los temas |
| [x starship fz](/es/mod/starship/fz.md) | Una lista interactiva que muestra vistas previas de todos los temas |
| [x starship which](/es/mod/starship/which.md) | Obtener la ruta del archivo de configuración del tema especificado |
| [x starship update](/es/mod/starship/update.md) | Actualizar toda la configuración de temas y los archivos de vista previa |
| [x starship use](/es/mod/starship/use.md) | Aplicar el tema especificado globalmente |
| [x starship unuse](/es/mod/starship/unuse.md) | Dejar de usar globalmente el tema |
| [x starship try](/es/mod/starship/try.md) | Intentar usar el tema especificado en este Shell actual |
| [x starship untry](/es/mod/starship/untry.md) | Cancelar el tema que se está probando en este Shell actual |
| [x starship current](/es/mod/starship/current.md) | Mostrar el tema de prompt que se está usando actualmente |
| [x starship feature](/es/mod/starship/feature.md) | Gestionar las funciones del tema actual |
| [x starship --](/es/mod/starship/--.md) | Usar los comandos nativos de starship |
