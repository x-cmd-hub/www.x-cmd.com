---
url: /es/mod/coin.md
---
# x coin

Ver las 100 criptomonedas con mayor capitalización bursátil desde la API pública de CoinPaprika


::: tip Los datos de mercado proceden de la API pública de CoinPaprika (no se requiere clave de API).
Los resultados se almacenan en caché durante 60 s, muy por debajo del límite de la versión gratuita.
:::


## Ejemplos

Ejemplo: Ver las 100 criptomonedas con mayor capitalización bursátil

```sh
x coin
```

Ejemplo: Ver los datos de mercado en la aplicación interactiva

```sh
x coin --app
```

Ejemplo: Generar los datos de mercado en formato CSV

```sh
x coin --csv
```

Ejemplo: Generar los datos de mercado en formato JSON

```sh
x coin --json
```
## Introducción



El módulo coin es un módulo CLI de CoinCap que el equipo de x-cmd encapsuló con Shell y AWK a partir de la API de CoinCap. Su objetivo es obtener información en tiempo real de la plataforma CoinCap de forma ligera y eficiente.



## Funciones principales
- Como módulo de x-cmd, el módulo coin ofrece una funcionalidad completa y lista para usar, además de un completado de línea de comandos amable.
- El módulo coin sigue en el diseño de sus comandos la filosofía de diseño de la CLI de x-cmd, lo que mantiene la coherencia con las demás CLI de x-cmd.
- Usa el sistema TUI de x-cmd para ofrecer una interfaz de línea de comandos consistente y fácil de usar.
- Junto con el módulo jo de x-cmd, la información devuelta se filtra e integra y luego se convierte en una presentación más legible, lo que mejora la experiencia del usuario.

## Uso

```sh
x coin
```