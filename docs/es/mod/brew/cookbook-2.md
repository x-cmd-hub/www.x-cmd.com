---
url: /es/mod/brew/cookbook-2.md
---

<Terminal demo="/cookbook/mod/brew.2.en.json" size="large" />

# x brew (2) - Estadísticas de descargas y privacidad de Homebrew

## Obtener las estadísticas oficiales de descargas de Homebrew

`x brew` permite ver los datos de descargas e instalaciones de los paquetes principales de Homebrew y del software en formato cask.

```sh
x brew analytics data
```

![x brew analytics data](/es/image/mod/brew.2_1.webp)

Además, admite indicar el formato de salida y el número de días a consultar. Por ejemplo, para mostrar en CSV los 10 paquetes cask de Homebrew más descargados en los últimos 30 días:

```sh
x brew analytics data cask --csv --30 | head -n 10
```

## Desactivar el seguimiento de análisis de Homebrew

Por defecto, Homebrew recopila datos de uso, como las instalaciones, desinstalaciones y actualizaciones de software, para mejorar la experiencia de instalación y uso.

Si te preocupa, puedes desactivarlo con el siguiente comando:

```sh
x brew analytics off
```


---
[Más] Para más información sobre el módulo brew, visita el sitio web de x-cmd: x-cmd.com/mod/brew
