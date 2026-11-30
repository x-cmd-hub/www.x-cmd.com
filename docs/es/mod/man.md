---
url: /es/mod/man.md
---
# x man

Un comando man mejorado para explorar y buscar páginas de man interactivamente, con referencia rápida tldr y explicación de la línea de comandos

## Ejemplos

Ejemplo: Explorar interactivamente todas las páginas de man con fzf

```sh
x man
```

Ejemplo: Ver la página de man del comando ssh

```sh
x man ssh
```

Ejemplo: Ver la referencia rápida de tldr para ssh

```sh
x man :ssh
```

Ejemplo: Buscar páginas de man que contengan 'disk'

```sh
x man -k disk
```

Ejemplo: Listar y seleccionar páginas de man usando fzf

```sh
x man --fzf
```

Ejemplo: Explicar las opciones del comando tar usando mankier

```sh
x man --explain "tar -czvf"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x man -k](/es/mod/man/-k.md) | Buscar palabra clave en páginas de man |
| [x man --explain](/es/mod/man/--explain.md) | Explicar comandos usando mankier |
| [x man --fzf](/es/mod/man/--fzf.md) | Listar todas las páginas de man del sistema actual usando fzf |
