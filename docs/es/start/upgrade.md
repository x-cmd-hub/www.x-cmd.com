---
url: /es/start/upgrade.md
---

# Actualizar a la última versión

## Inicio rápido

```bash
x upgrade
```

O bien, vuelve a ejecutar el script de instalación:

```bash
eval "$(curl https://get.x-cmd.com)"
```

## Explicación

Solo publicamos versiones que han superado nuestras pruebas internas más estrictas. `latest` siempre apunta a la última versión estable y el script de instalación descarga y actualiza automáticamente.

**Métodos de actualización:**

::::ol
:::li Con el script de instalación
`eval "$(curl https://get.x-cmd.com)"` — este script sirve tanto para la primera instalación como para las actualizaciones.
:::
:::li Con el comando `x upgrade`
Este comando comprueba primero si existe una versión nueva y, si es así, aplica el método 1.
:::
::::

## La actualización no afecta a los shells abiertos

Para garantizar la estabilidad de los shells abiertos y la fiabilidad al ejecutar scripts de POSIX Shell, el proceso de actualización no borra el código existente de x-cmd. Los entornos de shell que ya han cargado una versión anterior no se ven afectados por la versión nueva.

::::ol
:::li Ejemplo de escenario
1. Tienes un shell abierto (Shell-A) que ha cargado la versión a la que apunta `latest` (por ejemplo, v0.1.15)
2. Ejecutas una actualización y `latest` pasa a apuntar a v0.2.0
3. Tras la actualización:
   - Shell-A sigue usando x-cmd v0.1.15
   - Los shells que abras a partir de ahora usarán x-cmd v0.2.0
:::
:::li ¿Qué ocurre con el shell que ejecutó el comando de actualización?
1. Si el shell que ejecutó el comando de actualización aún no había cargado x-cmd, cargará la última versión tras la actualización
2. Si el shell que ejecutó el comando de actualización ya había cargado x-cmd, no cargará de inmediato la última versión tras la actualización. El sistema inicia un nuevo shell dentro de ese shell y allí carga la última versión de x-cmd
:::
::::

## [Modo de ejecución de x-cmd](/es/start/shell.md)

### x-cmd como biblioteca de POSIX Shell

Para POSIX Shell, x-cmd es una biblioteca y no un script o comando externo. Por eso resulta muy difícil hacer hot-plugging.

Se intentó el hot-plugging, pero, debido a las modificaciones frecuentes de variables de entorno (los usuarios también las modifican al usar el shell) y a la necesidad de mantener el funcionamiento eficiente de x-cmd así como la simplicidad y mantenibilidad del código, este diseño acabó abandonándose. Por eso el diseño evita cargar distintas versiones de x-cmd en un mismo shell, **garantizando que se cargue una sola vez**.

### Para Nushell, Elvish, Tcsh, Xonsh, Powershell

En estos shells, x-cmd se parece más a un comando externo; por ahora no hay bloqueo de la versión de x-cmd en los shells no POSIX que estén abiertos.

En el futuro está previsto bloquear la versión de x-cmd también en los entornos de shell no POSIX, para mejorar la estabilidad del entorno.
