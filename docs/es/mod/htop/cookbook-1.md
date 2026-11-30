---
url: /es/mod/htop/cookbook-1.md
---

# x htop - Herramienta de monitorización del sistema en tiempo real

## Instalar y usar htop en un momento

htop es una potente herramienta interactiva de monitorización del sistema que muestra en tiempo real el uso de procesos, CPU, memoria, disco y red. El módulo `x htop` simplifica la instalación y el uso de htop, de modo que puedes arrancarlo rápido incluso en entornos donde no está preinstalado. Usa `pixi` (un gestor de paquetes rápido; consulta [https://prefix.dev/](https://prefix.dev/) para los detalles o ejecuta `x pixi --help`) y completa la instalación automáticamente en segundo plano.

### Inicio rápido

```bash
x htop
```

Esto lanza una interfaz interactiva de procesos que distingue por color los distintos tipos de proceso y te da una vista clara del uso de los recursos del sistema.

Esto instala (si hace falta) y arranca htop automáticamente, mostrando la información de los recursos del sistema en tiempo real. Puedes usar los comandos integrados de htop para navegar y operar, como ordenar procesos o ver sus detalles.

<!-- ![x htop](/es/image/mod/htop.1.webp) *(La captura de pantalla debe reemplazarse por la imagen real)* -->

### Pasar parámetros directamente al comando original

`x htop` permite pasar parámetros directamente al comando htop. Por ejemplo, para ver la ayuda de htop:

```bash
x htop -- -h        # Equivale a ejecutar directamente el comando `htop -h`.
x htop -- -u user   # Muestra solo los procesos del usuario indicado
```

## Características

*   **Interfaz interactiva**: admite la operación con ratón y teclado
*   **Visualización en color**: muestra de forma intuitiva el uso de CPU y memoria
*   **Árbol de procesos**: muestra las relaciones entre los procesos
*   **Actualización en tiempo real**: refresca los datos de forma dinámica

::: tip
En la interfaz de htop:
- Pulsa `P` para ordenar por CPU
- Pulsa `M` para ordenar por memoria
- Pulsa `T` para ordenar por tiempo de ejecución
- Pulsa `F5` para alternar la vista de árbol de procesos
:::

## Resumen

El módulo `x htop` ofrece una forma sencilla y cómoda de usar htop para monitorizar los recursos del sistema. Con el soporte de pixi se ahorra el engorro de instalar htop a mano y puedes usar directamente los comandos de htop y sus parámetros. Así, `x htop` es una herramienta de monitorización eficiente y fácil de usar.
