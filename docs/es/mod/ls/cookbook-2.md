---
url: /es/mod/ls/cookbook-2.md
---

# x ls (2) - Ver la información del sistema

## Ver la información de los procesos

`x ls :ps` ofrece una aplicación interactiva que te ayuda a ver rápidamente todos los procesos en marcha del sistema actual y su información básica (como el PID, el uso de memoria, etc.). Resulta útil para quien necesita revisar y controlar procesos a menudo.

```sh
x ls :ps
```

![x ls :ps 1](/es/image/mod/ls.2_1.webp)

![x ls :ps 2](/es/image/mod/ls.2_2.webp)

- En la aplicación interactiva:
   - Puedes recorrer los distintos procesos con atajos de teclado y ver la información detallada de cada uno.
   - Tras seleccionar un proceso y pulsar Enter, se ofrece un menú de operaciones rápidas para el siguiente paso, como ver los detalles o terminar el proceso.

## Ver la información de la CPU

`x ls :cpu` permite ver rápidamente la configuración y el estado de la CPU del sistema actual, incluido el modelo del procesador, el número de núcleos, el número de hilos, etc.

```sh
x ls :cpu
```

![x ls :cpu](/es/image/mod/ls.2_3.webp)

## Ver la información de la memoria virtual

`x ls :mem` muestra el uso de memoria virtual del sistema actual, con la memoria total, la memoria usada, la memoria libre y otros indicadores.

```sh
x ls :mem
```

![x ls :mem](/es/image/mod/ls.2_4.webp)

---
[Más] Si quieres saber más sobre el módulo ls, visita el sitio oficial de x-cmd - x-cmd.com/mod/ls
