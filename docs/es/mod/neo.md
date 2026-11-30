---
url: /es/mod/neo.md
---
# x neo

Neofetch es una versión actualizada de screenfetch, donde "neo" significa "new".

X-CMD lo interpreta como Neo (de The Matrix). El subcomando

predeterminado "fetch" ofrece una funcionalidad similar a neofetch.



A largo plazo, neo evolucionará hasta convertirse en un agente de IA que

ayude a los usuarios a administrar y comprender su sistema operativo

en función de la información del sistema. Pronto ofreceremos "x neo chat"

para una asistencia interactiva del sistema operativo.



Actualmente, muestra el sistema operativo, el kernel, el tiempo de actividad,

los paquetes, el shell, el entorno de escritorio, el gestor de ventanas, la

CPU, la GPU, la memoria y otra información del sistema, junto con logotipos

de distribución en arte ASCII. Admite logotipos de arte ASCII estándar y

grandes, varios modos de visualización (mini/std/all/llm/ui) y widgets de

información personalizables.


::: tip Usa 'x neo logo ls' para ver todos los logotipos de distribución soportados
Usa 'x neo logo large &lt;name&gt;' para mostrar arte ASCII grande

Usa 'x neo --cfg' para configurar el comportamiento de inicio
:::


## Ejemplos

Mostrar información del sistema con la configuración predeterminada

```sh
x neo
```

Mostrar toda la información disponible del sistema

```sh
x neo fetch --all
```

Listar todos los logotipos de distribución soportados

```sh
x neo logo ls
```

Imprimir el logotipo de arte ASCII de Arch Linux

```sh
x neo logo print arch
```

Imprimir el logotipo grande de Arch Linux

```sh
x neo logo large arch
```

Mostrar la información mínima del sistema

```sh
x neo fetch --mini
```

Mostrar la información del sistema sin logotipo

```sh
x neo fetch --no-logo
```

Configurar el comportamiento de inicio

```sh
x neo --cfg
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x neo fetch](/es/mod/neo/fetch.md) | Mostrar información del sistema (comando predeterminado) |
| [x neo logo](/es/mod/neo/logo.md) | Operaciones de logotipos: imprimir logotipos de arte ASCII |
| [x neo update](/es/mod/neo/update.md) | Actualizar el módulo neo |
| [x neo boot](/es/mod/neo/boot.md) | Operaciones de arranque para la pantalla de inicio |
| [x neo fastfetch](/es/mod/neo/fastfetch.md) | Ejecutar el comando fastfetch |
| [x neo --cfg](/es/mod/neo/--cfg.md) | Configurar los ajustes de neo (modos de inicio, tmux y ssh) |
