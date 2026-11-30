---
url: /es/mod/ohmyposh.md
---
# x ohmyposh

Oh-my-posh es una herramienta multiplataforma para renderizar tu prompt.

Puede usar la misma configuración en cualquier lugar para ofrecer una experiencia consistente, estés donde estés.

Para una guía detallada sobre cómo empezar, consulta la documentación en https://ohmyposh.dev



El módulo ohmyposh es una potente mejora para oh-my-posh, diseñada para que personalizar los temas sea muy sencillo. Te permite descargar paquetes de recursos de temas, lo que simplifica el cambio entre distintos aspectos.

Este módulo también incluye una práctica función de vista previa de temas, que permite previsualizar directamente varios temas en la línea de comandos. Así, elegir y cambiar de tema resulta mucho más fluido.


::: tip
La función try/untry de este módulo solo es compatible actualmente con entornos bash y zsh.
:::

::: tip
Usar el tema del módulo ohmyposh anulará la variable POSH_THEME del entorno actual
:::

::: tip
El tema 1_shell es incompatible con xonsh. Para más detalles, consulta github.com/JanDeDobbeleer/oh-my-posh/issues/6282.
:::


## Ejemplos

Invoca el comando `x ohmyposh fz` para previsualizar interactivamente el tema de oh-my-posh

```sh
x ohmyposh
```

Usar el tema montys globalmente

```sh
x ohmyposh use montys
```

Usar globalmente un tema de configuración personalizado

```sh
x ohmyposh use <custom file path>
```

Dejar de usar el tema que se aplica globalmente

```sh
x ohmyposh unuse
```

Probar el tema agnoster en esta Shell actual

```sh
x ohmyposh try agnoster
```

Ver la configuración del tema que se usa actualmente

```sh
x ohmyposh current
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ohmyposh ls](/es/mod/ohmyposh/ls.md) | Listar todos los temas |
| [x ohmyposh fz](/es/mod/ohmyposh/fz.md) | Una lista interactiva que muestra vistas previas de todos los temas |
| [x ohmyposh which](/es/mod/ohmyposh/which.md) | Obtener la ruta del archivo de configuración del tema especificado |
| [x ohmyposh update](/es/mod/ohmyposh/update.md) | Actualizar todas las configuraciones y los archivos de vista previa de los temas |
| [x ohmyposh use](/es/mod/ohmyposh/use.md) | Aplicar el tema especificado globalmente |
| [x ohmyposh unuse](/es/mod/ohmyposh/unuse.md) | Dejar de usar el tema aplicado globalmente |
| [x ohmyposh try](/es/mod/ohmyposh/try.md) | Probar el tema especificado en esta Shell actual |
| [x ohmyposh untry](/es/mod/ohmyposh/untry.md) | Cancelar el tema que está probando la Shell actual |
| [x ohmyposh current](/es/mod/ohmyposh/current.md) | Mostrar el tema de prompt que se usa actualmente |
| [x ohmyposh feature](/es/mod/ohmyposh/feature.md) | Gestionar las características del tema actual |
| [x ohmyposh --](/es/mod/ohmyposh/--.md) | Usar los comandos nativos de oh-my-posh |
