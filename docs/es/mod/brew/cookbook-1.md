---
url: /es/mod/brew/cookbook-1.md
---

<Terminal demo="/cookbook/mod/brew.1.cn.json" size="large" />

# x brew (1) - Interfaz interactiva y gestión de espejos

## Búsqueda interactiva de software

Al ejecutar `x brew`, **x-cmd** abre una app interactiva con `fzf` donde puedes buscar distintas herramientas de software y su información de instalación.

```sh
x brew
```

![x brew](/es/image/mod/brew.1_1.webp)

En la app interactiva, la columna de la izquierda muestra los nombres de paquete de las herramientas y el panel de la derecha muestra información de instalación como la versión y las dependencias.

## Cambiar la fuente espejo de Homebrew

`x brew` usa el archivo `$HOMEBREW_PREFIX/etc/homebrew/brew.env` para configurar las fuentes de descarga de `Homebrew`.

Usa el siguiente comando para apuntar las descargas de `Homebrew` al espejo de Tsinghua:

```sh
x brew mirror set tuna
```

Además, `x brew` admite espejos de Alibaba Cloud, USTC y otros. Puedes verlos ejecutando `x brew mirror ls`.

## Comandos habituales

::::ul
:::li Instalar un paquete
```sh
x brew install node
```
:::

:::li Buscar paquetes
```sh
x brew search python
```
:::

:::li Listar lo instalado
```sh
x brew list
```
:::

:::li Actualizar todo
```sh
x brew upgrade all
```
:::
::::

::: tip
¿Las descargas con Homebrew van lento en macOS? Prueba `x brew mirror set tuna` para cambiar al espejo de Tsinghua.
:::

---
[Más] Para saber más del módulo brew, visita el sitio oficial de x-cmd: x-cmd.com/mod/brew
