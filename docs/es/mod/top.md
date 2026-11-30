---
url: /es/mod/top.md
---
# x top

Muestra información de procesos en tiempo real con una interfaz de usuario interactiva mejorada.

Usa automáticamente bottom (btm) para una mejor visualización cuando está disponible.

Recurre al comando top del sistema en entornos no TTY.


::: tip En el modo interactivo, bottom se descargará automáticamente. Si desea desinstalarlo, puede usar el comando 'x env gc bottom'.
Para más información sobre bottom, visite https://x-cmd.com/pkg/bottom
:::


## Ejemplos

Ejemplo: Iniciar el visor de procesos interactivo con bottom

```sh
x top
```

Ejemplo: Iniciar explícitamente el visor de procesos bottom

```sh
x top btm
```

Ejemplo: Ejecutar directamente el comando top del sistema

```sh
x top --
```

Ejemplo: Iniciar bottom en modo básico

```sh
x top btm --basic
```

Ejemplo: Comprobar si la salida está canalizada y recurrir a top del sistema

```sh
echo test | x top
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x top btm](/es/mod/top/btm.md) | Iniciar el visor de procesos bottom |
| [x top --](/es/mod/top/--.md) | Ejecutar directamente el comando top del sistema |
