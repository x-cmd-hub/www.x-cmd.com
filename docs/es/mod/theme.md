---
url: /es/mod/theme.md
---
# x theme

Usar el tema del indicador de la línea de comandos y gestionar globalmente el estilo de visualización de todos los componentes interactivos relacionados con x.

Si desea ver más temas en línea, visite https://x-cmd.com/theme/


::: tip
La variable `___X_CMD_THEME_RELOAD_DISABLE` controla si el tema se carga
:::


## Ejemplos

Abrir el cliente de vista previa del tema para elegir el tema

```sh
x theme
```

Ver la configuración de temas que se usa actualmente.

```sh
x theme current
```

Usar y establecer el tema 'robby' como tema del indicador

```sh
x theme use robby
```

Intentar usar emoji de festival en el tema actual

```sh
x theme feature try emoji -t festival
```

Establecer la característica global del tema para habilitar las características transitorias de forma predeterminada

```sh
x theme feature use transient_enable always
```

Establecer la característica global del tema para deshabilitar las características transitorias de forma predeterminada

```sh
x theme feature use transient_enable never
```
## Introducción



El módulo `theme` se usa para gestionar globalmente el estilo de visualización de todos los widgets relacionados con `x`. Con una compatibilidad similar a la de x-cmd, `theme` se puede usar con ash, dash, bash y zsh.



Los temas que se definen en `theme` no solo afectan a la visualización del prompt, sino también a la paleta de colores de los widgets interactivos que ofrece x-cmd, como la del widget de tablas, tan usado en x-cmd, que se ajusta según cambia el color del tema `theme`.



Ya existen muchas buenas soluciones para mejorar la visualización en la línea de comandos, como oh-my-zsh, oh-my-bash y zinit.



Al implementar el módulo `theme`, además de intentar alcanzar a los anteriores en cuanto a funcionalidad, lo que más nos importa es cómo puede el módulo `theme` percibir el entorno para realizar esos ajustes y ofrecer la mejor experiencia de uso.



En cuanto al rendimiento, ya hemos detectado problemas de eficiencia al usar **MSYS** en Windows (como git-for-windows) y hemos hecho los ajustes y adaptaciones correspondientes.



## Intentos de percepción y adaptación al entorno


1. Salto de línea automático en rutas largas: cuando la ruta actual que se muestra es muy larga, el prompt se divide automáticamente en varias líneas para mantener la visibilidad y la comodidad al escribir comandos.
2. Detectar si se trata de vscode, gnome (la terminal del sistema con el fondo rojo oscuro por defecto en Ubuntu) o apple terminal, y cambiar el tema de la línea de comandos en consecuencia.
3. Usar htag (host tag) para marcar si el servidor local está en el entorno de producción o en el de desarrollo. Para más detalles, consulta `x htag --help`; además, avisa de los entornos de producción importantes.
4. Detectar si la terminal admite 8 colores, 256 colores o color real, y ajustar los colores automáticamente.
5. Mostrar u ocultar información según el tipo de carpeta de proyecto (git? node? python?).



## Temas y `l`



Las características de percepción del entorno que se mencionan arriba no las ofrecen todos los esquemas de temas actuales. El esquema de tema por defecto más completo que hoy ofrece estas funciones es `l`.



Respecto al diseño de los temas oficiales de la serie `l`, las prioridades de diseño son:
1. Experiencia de interacción con la línea de comandos (ayudar a escribir rápido los comandos correctos y obtener con claridad el resultado del comando y el estado de finalización).
2. Supervivencia en los distintos terminales por defecto (diseñado con los 8 colores del sistema para simplificar el efecto y reducir el impacto en el rendimiento del sistema).
3. La comodidad de un uso prolongado tiene prioridad sobre los efectos visuales.



## Temas personalizados



Hemos tenido en cuenta la configurabilidad, pero como todavía estamos observando y ajustando, recomendamos empezar por usar los temas que ofrecemos. Para quienes quieran personalizar su tema, ofrecemos tres opciones de diseño:
1. Personalizar la paleta de colores de un tema mediante variables de entorno.
2. Personalizar la visualización de los widgets reimplementando ciertas funciones a partir de un tema.
3. Redefinir las funciones del tema y crear uno nuevo, reutilizando las funciones oficiales de widgets del tema.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x theme ls](/es/mod/theme/ls.md) | Listar todos los temas |
| [x theme use](/es/mod/theme/use.md) | Usar el tema del indicador de la línea de comandos globalmente |
| [x theme unuse](/es/mod/theme/unuse.md) | Desactivar el tema |
| [x theme try](/es/mod/theme/try.md) | Probar el tema en la sesión actual |
| [x theme untry](/es/mod/theme/untry.md) | Cancelar el tema establecido por el comando 'try' |
| [x theme update](/es/mod/theme/update.md) | Actualizar el paquete de recursos del tema |
| [x theme font](/es/mod/theme/font.md) | Usar el módulo font para descargar fuentes |
| [x theme current](/es/mod/theme/current.md) | Mostrar el tema del indicador que se usa actualmente |
| [x theme feature](/es/mod/theme/feature.md) | Administrar las características del tema actual |
| [x theme statusline](/es/mod/theme/statusline.md) | Administrar el componente de línea de estado para Claude Code |
