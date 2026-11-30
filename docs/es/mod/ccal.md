---
url: /es/mod/ccal.md
---
# x ccal

El módulo ccal es una herramienta de calendario de terminal diseñada para usuarios de habla china.

Ofrece una vista clara de los calendarios gregoriano y lunar, incluidos los términos solares,

los festivos chinos tradicionales, el ciclo sexagenario (tian gan y di zhi),

el ciclo de seis días y la guía diaria del almanaque sobre actividades afortunadas y desafortunadas.

Ideal para consultar fiestas chinas o usar el calendario tradicional en la planificación diaria.



Listo para agentes de IA:
- Salida estructurada (YML/TSV/CSV) diseñada para el análisis de IA y la integración de herramientas
- Datos rico de tiaoxiu (调休放假): festivos, días laborables de recuperación y horarios de fin de semana
- Offline-first: datos del calendario lunar incluidos, sin llamadas a API externas
- Conversión precisa de fechas lunares, incluidos los meses intercalares
- Soporte de planificación de festivos de todo el año para agentes con conciencia de agenda


::: tip Detección automática del modo de salida:
- TTY (terminal): salida en tabla coloreada
- Pipe/sin TTY: salida en formato YML o TSV (analizable por IA)

Usa --yml&#124;--tsv&#124;--csv&#124;--tty para forzar un formato específico
:::


## Ejemplos

Ver calendario de forma interactiva (equivalente a 'x ccal fz')

```sh
x ccal
```

Ver el calendario del 9 de mayo de 2026

```sh
x ccal info --yml 2026-05-09
```

Ver el calendario de hoy

```sh
x ccal t
```

Listar los datos del mes de mayo de 2026

```sh
x ccal ls --yml 2026-05
```

Listar los datos del año 2026

```sh
x ccal ls --yml 2026
```

Ver los ±7 días alrededor del 9 de mayo de 2026

```sh
x ccal around --yml 2026-05-09
```

Ver los próximos festivos y fines de semana desde mayo de 2026

```sh
x ccal tiaoxiu --yml 2026-05-01
```

Ver el calendario de vacaciones de los próximos 30 días

```sh
x ccal tiaoxiu -n 30
```

Ver los festivos de todo el año 2026

```sh
x ccal tiaoxiu -n 365 2026-01
```

Mostrar solo festivos y días laborables, excluir el descanso normal de fin de semana

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

Ver interactivamente los términos solares, festivos y días de trabajo compensado de cada mes

```sh
x ccal fzm
```

## Uso

```sh
x ccal [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--cfg` | Configuración para la nomenclatura de los días de la semana, la visualización de actividades afortunadas/desafortunadas, etc. |
| `--cur` | Gestión de los valores predeterminados de la sesión actual para ccal |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ccal fz](/es/mod/ccal/fz.md) | Usar fzf para ofrecer un calendario interactivo que permite saltar rápidamente a fechas o festivos concretos |
| [x ccal fzm](/es/mod/ccal/fzm.md) | Ver interactivamente los términos solares, festivos y días de trabajo compensado de cada mes |
| [x ccal fzy](/es/mod/ccal/fzy.md) | Ver interactivamente las fechas de las fiestas tradicionales, los animales del zodiaco y los meses intercalares de cada año |
| [x ccal around](/es/mod/ccal/around.md) | Ver los ±7 días alrededor de una fecha indicada (15 días en total), con datos del calendario a nivel de día.



Datos ofrecidos: fecha, fecha lunar, jianchu (值星), día de la semana, jieqi, xiuxi (休/工), yi (宜), ji (忌), festivo |
| [x ccal tiaoxiu](/es/mod/ccal/tiaoxiu.md) | Ver los próximos festivos, fines de semana y días de trabajo compensado a partir de una fecha de inicio.



Campos de salida: fecha, día de la semana, xiuxi (假/工/休), motivo
- 假 = festivo (fiesta oficial o fin de semana adyacente a un festivo)
- 工 = día laborable (trabajo compensado)
- 休 = día de descanso (fin de semana normal) |
| [x ccal info](/es/mod/ccal/info.md) | Ver información detallada del calendario para una fecha indicada, por defecto el día actual.



Campos proporcionados: fecha, fecha lunar, días del mes lunar, jianchu (值星), día de la semana,

bazi (干支), jieqi (节气), jieqi_next, festivo, xiuxi (休/工), yi (宜), ji (忌) |
| [x ccal ls](/es/mod/ccal/ls.md) | Listar los datos del calendario en varios formatos (vista de día/semana/mes/año).



Datos proporcionados:
- Vista de día/mes: fecha, fecha lunar, jianchu (值星), día de la semana, jieqi, xiuxi (休/工), yi (宜), ji (忌), festivo
- Resumen del mes: año_mes, lista de jieqi, tiaoxiu_xiu (descanso), tiaoxiu_gong (trabajo)
- Vista del año: año, xuanyuan, signo del zodiaco, meses intercalares, chunjie, qingming, duanwu, zhongqiu |
| [x ccal update](/es/mod/ccal/update.md) | Actualizar los datos de recursos de ccal |
| [x ccal datadir](/es/mod/ccal/datadir.md) | Mostrar la ruta local de los datos de recursos de ccal y la URL de descarga.

Si los datos aún no están instalados, muestra una sugerencia de instalación y la URL. |
