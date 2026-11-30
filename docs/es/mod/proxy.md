---
url: /es/mod/proxy.md
---
# x proxy

Herramienta para configurar el proxy

## Ejemplos

Establecer todas las variables de entorno relacionadas con el proxy en 127.0.0.1:7070

```sh
x proxy set 127.0.0.1:7070
```

Desestablecer todo el proxy en el entorno del shell

```sh
x proxy unset
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x proxy set](/es/mod/proxy/set.md) | Establecer el proxy en el entorno del shell; si no se da ningún parámetro, se mostrarán los ajustes actuales (como http_proxy, https_proxy) |
| [x proxy unset](/es/mod/proxy/unset.md) | Desestablecer todo el proxy en el entorno del shell |
| [x proxy ls](/es/mod/proxy/ls.md) | Mostrar todas las variables de entorno relacionadas con el proxy |
