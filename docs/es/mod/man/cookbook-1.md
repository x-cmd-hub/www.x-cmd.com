---
url: /es/mod/man/cookbook-1.md
---

# x man - El comando man mejorado

El comando `x man` es una mejora del comando `man` estándar: hace más cómoda la consulta y el uso de las páginas de manual, con búsqueda difusa mediante `fzf`, explicaciones de comandos con `mankier` y acceso directo a las páginas de tldr.

## Inicio rápido

```sh
x man ls          # Ver el manual de ls
x man git         # Ver el manual de git
```

## Uso básico

El uso básico del comando `x man` es el siguiente:

```bash
x man [OPTION] [keyword]
```

O usa una sintaxis más concisa:

```bash
x man :[keyword]
```

`keyword` es el comando o la palabra clave que quieres consultar.

## Funciones principales

### 1. Búsqueda difusa con fzf

`x man` usa `fzf` por defecto y ofrece una lista interactiva de páginas de manual, para que encuentres rápido la documentación que buscas. Pruébalo directamente ejecutando `x man` sin ningún parámetro:

```bash
x man
```

<!-- ![x man fzf](/es/image/mod/xman_fzf.png)  *(Sustituir por la captura real)* -->
*(Sustituye `/image/mod/xman_fzf.png` por la ruta real del archivo de la captura de pantalla)*

### 2. Acceso directo a las páginas de tldr

Usa el prefijo `:` para consultar rápido las páginas de tldr:

```bash
x man :ssh
```

Esto muestra directamente la página de tldr del comando `ssh`, con instrucciones de uso concisas y claras.

### 3. Explicar comandos con mankier

Usa la opción `--explain` o `-e` para obtener explicaciones más detalladas de los comandos con `mankier`:

```bash
x man -e ssh
```

Esto hace que `mankier` explique el comando `ssh`, con descripciones más fáciles de entender.

### 4. Buscar páginas de manual por palabra clave

Usa la opción `-k` para buscar páginas de manual por palabra clave:

```bash
x man -k disk
```

Esto muestra en una interfaz interactiva todas las páginas de manual que contienen la palabra clave "disk".

## Uso avanzado

### Configuración personalizada (función futura, solo perspectiva)

Las versiones futuras podrían admitir configuraciones personalizadas, como elegir un tema de `fzf` u otras opciones de personalización.

## Resumen

El comando `x man` mejora mucho la eficiencia al buscar y usar páginas de manual al integrar herramientas como `fzf` y `mankier`. Ya sea para consultar rápido la documentación de un comando o para entender en profundidad cómo se usa, `x man` te ofrece soluciones cómodas.
Visita [https://x-cmd.com/mod/man](https://x-cmd.com/mod/man) para más información.
