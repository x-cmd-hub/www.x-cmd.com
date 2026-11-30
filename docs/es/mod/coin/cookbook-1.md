---
url: /es/mod/coin/cookbook-1.md
---

# x coin - Visor de información de la plataforma CoinCap

El módulo `x coin` es una potente herramienta de línea de comandos para acceder cómodamente a la información sobre criptomonedas de la plataforma CoinCap. Sin engorrosas operaciones web, obtienes los datos que necesitas con comandos sencillos.

::: tip
Debido a que la Public API de la que depende no está disponible, el módulo coin no está operativo por ahora. Estamos buscando soluciones alternativas, estate atento
:::

## Inicio rápido

Tras instalar `x-cmd`, puedes usar directamente el comando `x coin`. Este módulo ofrece varias formas de consultar la información de la plataforma CoinCap: aplicación interactiva, formato CSV y formato JSON.

### Aplicación interactiva (`--app`)

¿Quieres ver los datos de forma más intuitiva? Usa el parámetro `--app` para lanzar la aplicación interactiva:

```bash
x coin --app
```

La aplicación te ofrece una interfaz amable para consultar con facilidad información en tiempo real de distintas criptomonedas.


### Formato CSV (`--csv`)

Si necesitas importar los datos en hojas de cálculo u otras herramientas de análisis de datos, puedes usar el parámetro `--csv` para exportar los datos en formato CSV:

```bash
x coin --csv > coin_data.csv
```

Esto guarda la información de criptomonedas de la plataforma CoinCap en el archivo `coin_data.csv`.


### Formato JSON (`--json`)

Si prefieres los datos en formato JSON, puedes usar el parámetro `--json`:

```bash
x coin --json
```

Esto muestra la información de criptomonedas de la plataforma CoinCap en formato JSON, lo que facilita su procesamiento desde programas.


## Uso avanzado (podría admitirse en el futuro)

Las próximas versiones podrían añadir funciones más avanzadas, como:

:::: ul
::: li **Filtrado y ordenación**
Acota u ordena las filas por métricas como la capitalización de mercado o el precio.
:::
::: li **Campos personalizados**
Elige qué columnas imprimir para que la tabla siga siendo compacta.
:::
::: li **Frecuencia de actualización**
Permite que los usuarios intensivos ajusten cada cuánto se actualizan las cotizaciones.
:::
::::

## Gestión de errores y avisos

El módulo `x coin` se propone manejar distintas situaciones de error y ofrece mensajes de aviso claros. Por ejemplo, los fallos de conexión de red o los errores en las peticiones de la API van acompañados del aviso correspondiente.


## Más información

Visita nuestra homepage para más información: [https://x-cmd.com](https://x-cmd.com)


Esperamos que esta breve introducción te ayude a empezar rápido con el módulo `x coin`. Si tienes preguntas o sugerencias, no dudes en contactarnos.
