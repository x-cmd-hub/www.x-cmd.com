---
url: /es/mod/paru.md
---
# x paru

`x paru` es una herramienta de mejora para el ayudante AUR `paru`, diseñada para usuarios de Arch Linux.

Simplifica en gran medida el proceso de buscar, seleccionar e instalar paquetes al integrar `fzf`, una potente herramienta de búsqueda difusa interactiva.

Encapsula las funcionalidades habituales de `paru` en subcomandos más intuitivos, como `ls` (para listar los paquetes instalados) e `info` (para ver información detallada de los paquetes), ofreciendo así a los usuarios una experiencia de gestión de paquetes más eficiente y amigable.

## Ejemplos

Usar fzf como interfaz interactiva para seleccionar las aplicaciones que quieres instalar

```sh
x paru fz
```

Ver los detalles del paquete 'x-cmd'

```sh
x paru info x-cmd
```

Ver la lista de paquetes

```sh
x paru ls
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x paru fz](/es/mod/paru/fz.md) | Usa fzf como interfaz interactiva para seleccionar las aplicaciones que quieres instalar |
| [x paru ls](/es/mod/paru/ls.md) | Ver la lista de paquetes |
| [x paru info](/es/mod/paru/info.md) | Ver información detallada sobre un paquete |
