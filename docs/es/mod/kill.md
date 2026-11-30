---
url: /es/mod/kill.md
---
# x kill

Comando kill mejorado con terminación recursiva de procesos, terminación por puerto, listado de señales y más

## Ejemplos

Ver todas las señales disponibles del sistema actual mediante una TUI

```sh
x kill -l
```

Listar todas las señales en formato JSON

```sh
x kill -l --json
```

Terminar todos los procesos que escuchan en los puertos 80 y 443

```sh
x kill byport
```

Precaución: terminar recursivamente el proceso 1234 y todos sus procesos secundarios

```sh
x kill tree 1234
```

Precaución: terminar recursivamente el proceso 1234 con la señal KILL

```sh
x kill tree -s KILL 1234
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x kill --ls](/es/mod/kill/--ls.md) | Listar las señales disponibles |
| [x kill byport](/es/mod/kill/byport.md) | Terminar procesos por puerto (actualmente solo admite los puertos 80/443) |
| [x kill byfp](/es/mod/kill/byfp.md) | Terminar procesos tras la verificación de la huella |
| [x kill tree](/es/mod/kill/tree.md) | Terminar recursivamente el proceso y todos sus procesos secundarios |
