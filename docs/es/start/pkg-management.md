---
url: /es/start/pkg-management.md
---

# Introducción y comparación de X-CMD PKG

Además de aprovechar al máximo las potentes capacidades de POSIX Shell, AWK y una serie de herramientas preinstaladas de Unix, los módulos de X-CMD usan numerosas herramientas externas potentes (como jq, yq, jj, fzf, etc.).

Queremos resolver directamente la descarga e instalación de esas dependencias de herramientas externas de forma segura y con el menor impacto posible en el entorno; en lugar de dejar esas instalaciones en manos de los usuarios, y menos aún molestar a los usuarios root.

Durante el desarrollo de los últimos tres años hemos investigado varias soluciones consolidadas. Las comparaciones siguientes no pretenden establecer cuál es superior o inferior, sino solo presentar la filosofía de diseño de pkg y los escenarios donde aplica.

## Características y filosofía de diseño de [`x pkg`](/es/pkg/.md)

<!-- > [Metadatos de pkg](/es/pkg/meta.md) · [Fuentes de software de pkg](/es/pkg/source.md) · [Detalles de implementación de pkg](/es/pkg/impl.md) -->

::::ul
:::li Soporte multiplataforma
Disponible en Windows, Linux, MacOS (el soporte para sistemas tipo BSD se añadirá más adelante)
:::

:::li Cantidad contenida de paquetes y versiones
Ahorra esfuerzo para implementar más supervisión de la cadena de suministro:

- Mantener el número en su mínimo posible cubriendo los escenarios habituales de desarrollo y operación de sistemas
- Mantener el número de versiones de software en su mínimo posible cubriendo las versiones habituales que se mantienen activas
- El software y las versiones que pkg no cubre se resuelven incorporando otros ecosistemas
:::

:::li Reducir la sobrecarga
Menos sobrecarga en el tamaño de descarga, el tiempo de carga y el tiempo de arranque
:::

:::li Minimizar los cambios en el entorno
Minimizar los cambios en el entorno; si los cambios son inevitables, indicarlos de forma explícita para evitar sorpresas que puedan provocar errores (No surprise).
:::
::::

## [`x pkg`](/es/pkg/.md) frente a los gestores de paquetes del sistema

Los gestores de paquetes del sistema son apt, dnf/yum, pacman, etc., los que proporcionan los fabricantes de la distribución del sistema.

::::ul
:::li Ventajas de la gestión de paquetes del sistema
1. Relativamente estables y fiables, con la mayor integración con el sistema operativo
2. x-cmd ya ha mejorado el uso diario en forma de módulos: [apt](/es/mod/apt.md)/[yum](/es/mod/yum.md)/[dnf](/es/mod/dnf.md)/[pacman](/es/mod/pacman.md)
:::
::::

### Limitaciones de la gestión de paquetes del sistema

::::ul
:::li Requiere privilegios de root
- En escenarios de operación a nivel de producción, a veces no se dispone de privilegios de root, o su uso no es recomendable
- Actualizar el software A puede actualizar de paso toda una serie de dependencias del sistema B, C y D, y esas actualizaciones de dependencias pueden hacer que el software existente falle, aumentando las variables que alteran la estabilidad del sistema
- En escenarios de operación se han observado problemas de software provocados por actualizaciones de dependencias del sistema que, para peor, ocurrieron durante una entrega o en una demo para clientes
- No compensa arriesgar los cambios en las dependencias del sistema por un jq, un fzf o un traceroute
- El riesgo alto conduce a una baja eficiencia de trabajo
:::

:::li Versiones del sistema demasiado antiguas
Tomemos fzf como ejemplo: la versión más reciente del 9 de octubre de 2024 es <u>0.55.0</u>:

| Sistema | Versión de fzf |
|--------|-------------|
| ubuntu 22.04 (LTS, con soporte hasta 2027) | 0.29.0 |
| ubuntu 24.04 | 0.44.1 |

- Las actualizaciones de distinto software en distribuciones del sistema con distintos posicionamientos son el resultado de equilibrados entre el posicionamiento del escenario y el coste de publicar y revisar
- Cada escenario de uso necesita el método de instalación que mejor le va; atender esa diversidad tiene un coste de uso, y [x install](/es/install/.md) existe para reducir ese coste
- Las versiones demasiado antiguas del software reducen la eficiencia del trabajo y hacen que el usuario vuelva a encontrarse bugs conocidos
- La inconsistencia provoca muchos bugs potenciales y problemas de uso: parámetros no soportados en herramientas intermedias de los scripts, errores de parámetros desconocidos que encuentra el usuario, fallos difíciles de reproducir por la caducidad de un parámetro
:::
::::

### Resumen

Los detalles de esas herramientas no son el sitio donde quieras perder tiempo en el trabajo. x-cmd pkg, simplemente ocupando espacio en el directorio HOME, puede:

- Mantener las versiones de las herramientas coherentes en un momento dado
- Usar las funciones de versiones más nuevas en condiciones seguras
- Minimizar el encuentro con bugs conocidos de versiones antiguas

## [`x pkg`](/es/pkg/.md) frente a nix | brew

1. No está disponible en Windows
2. Aunque para usarlo no hace falta root, para instalarlo sí
3. El personal de operaciones no tiene privilegios de root, o bien se le exige minimizar el uso de root para reducir el impacto sobre las dependencias del sistema; por tanto, en los entornos objetivo de la operación no se puede ni siquiera pensar en instalar nix y brew
4. La sobrecarga de la instalación es considerable, no es adecuado para usar en contenedores pequeños

## [`x pkg`](/es/pkg/.md) frente a [pixi](/es/mod/pixi.md) | [asdf](/es/mod/asdf.md) | [pkgx](/es/mod/pkgx.md)

| Característica | pixi | [`x pkg`](/es/pkg/.md) | asdf |
| --- | --- | --- | --- |
| Lenguaje de desarrollo | rust | posix shell | bash |
| Tamaño comprimido de la publicación y dependencias | 10MB | menos de 1.5MB | 3.3MB |
| Software total | 30000+ | 600+ | 800+ |
| Contenedor alpine | Muchas herramientas habituales no se ejecutan | Todas se ejecutan salvo unas pocas | No se ejecuta, necesita instalar bash y git |
| Mantenimiento del ecosistema | conda, comercial y comunitario | El equipo de x-cmd | Comunitario |

### Notas de la comparación

::::ul
:::li Indicador Alpine
- Para quienes usan contenedores Alpine a diario, la aplicabilidad dentro de contenedores Alpine es un indicador de diseño clave
- En teoría, los usuarios de contenedores no deberían entrar directamente en el contenedor a trabajar; pero en escenarios reales de prueba y desarrollo, esa necesidad es difícil de evitar
:::

:::li Pixi
- Pixi se apoya en el ecosistema conda: gran cantidad, alta calidad
- Desarrollado con Rust: excelente en tamaño, eficiencia de arranque y experiencia de uso
- El mayor problema actual de Pixi es que muchas herramientas habituales no se pueden usar en Alpine (como jq)
- El ecosistema conda no está disponible en OpenBSD, FreeBSD ni NetBSD; ese siempre ha sido el objetivo de x-cmd pkg
- x-cmd considera ahora pixi como complementario a pkg: algunos módulos de x-cmd usan herramientas de pixi, como [btop](/es/mod/btop.md) y [htop](/es/mod/htop.md); esos paquetes y herramientas no se han incorporado a x-cmd pkg
:::

:::li pkgx
- Una gran herramienta, iniciada por el desarrollador de Brew y desarrollada con Typescript
- Unos 1500+ paquetes en total
- El mayor problema: no se puede usar en Windows ni en Alpine
- Proporciona un módulo pkgx que ayuda a los usuarios interesados a instalarla y activarla rápidamente, con una TUI añadida
:::
::::

### Complementariedad con los ecosistemas anteriores y directrices de desarrollo

El software de esta sección es el más cercano a los escenarios objetivo y a la filosofía de diseño de x-cmd pkg. Directrices para el desarrollo futuro:

1. Controlar el alcance de gestión de pkg; el software que pixi/conda y pkgx cubren por completo no se incorporará a pkg bajo la premisa del punto 2 siguiente
2. Reducir los costes de elección del usuario:
   - Reforzar [x install](/es/install/.md), unificar los nombres de las herramientas y los paquetes, dejar todos los métodos de instalación a la vista
   - A través del empaquetado en módulos, evaluar de forma exhaustiva y usar los mejores métodos de uso: los más rápidos y los más seguros
   - Salvo que haya factores significativos como el impacto en el entorno del sistema o la seguridad, procurar que el usuario no tenga que quedarse dudando sobre si el paquete xx se usa mejor con pkg, pixi o pkgx

### asdf

**Con asdf siendo ya un ejemplo excelente, ¿por qué desarrollar x-cmd pkg**

::::ul
:::li Dependencia de bash
asdf está desarrollado en bash y requiere bash en el entorno
:::

:::li Dependencia de git
La instalación de asdf depende de git:

- asdf está orientado a escenarios de desarrollo, así que depender de git es una decisión técnicamente razonable
- x-cmd parte del escenario de operación:
  - En las máquinas de operación, git rara vez viene preinstalado: el entorno mínimo que se asume es una imagen Alpine
  - En 2022 no se encontró ninguna solución portable de git ni una alternativa madura, hasta que aparecieron los proyectos jj y pixi; hoy el [módulo asdf](/es/mod/asdf.md) resuelve el problema de la dependencia de git sobre esa base
  - Para instalar un software que quizá ocupe menos de <u>1MB</u>, descargar e instalar <u>40MB+</u> de git: esa sobrecarga es bastante grande
:::

:::li Problemas de red
Los metadatos de asdf se gestionan con git, y muchas direcciones de descarga de paquetes de software están fuera de China; por eso es difícil acelerar la red para la región de China.
:::
::::

**x-cmd ofrece el [módulo asdf](/es/mod/asdf.md)** para mejorar la experiencia de uso de asdf

1. Ofrece una TUI para que el usuario explore e instale paquetes/herramientas de forma interactiva
2. Cuando el entorno local no tiene git, x-cmd usa pkg para descargar jj y sustituir así la dependencia de git de asdf:
   - No instala jj, para reducir el impacto en el entorno
   - Si necesitas usar jj directamente en el entorno actual, puedes usar `x env try jj`; si necesitas instalarlo en el espacio del usuario actual, puedes usar `x env use jj`
3. Una vez activado el módulo asdf, x-cmd carga automáticamente la configuración de asdf, y el usuario ya no necesita gestionar el código de arranque de asdf en los archivos de configuración del shell

**El valor único de asdf**

La implementación interna de asdf usa nvm/rbenv/pyenv, por lo que puede reconocer sus archivos de configuración:

- Esas herramientas han reunido una gran cantidad de usuarios desarrolladores
- La herramienta env de x-cmd no es compatible con esos archivos de configuración; asdf será una herramienta todo en uno que quita toda preocupación
- Actualmente, x-cmd no usa los paquetes y herramientas de asdf salvo en el módulo asdf

:::details Otros modos de uso {open}
1. Usa directamente `x install asdf` para instalar asdf
2. Si al entorno le falta el git del que depende asdf, x-cmd instalará git a través de su propio sistema de gestión de paquetes sin afectar al entorno global
3. Como hay un módulo asdf diseñado para eso, usa directamente `x asdf`; si el módulo asdf no está disponible localmente, se disparará automáticamente la instalación oficial de asdf
:::

## Otras direcciones interesantes

::::ul
:::li wasm
- Seguimos de cerca la evolución de wasm
- x-cmd ha incorporado [wasmer](/es/pkg/wasmer.md), [wasmedge](/es/pkg/wasmedge.md) y [wasmtime](/es/pkg/wasmtime.md)
- El tamaño actual del runtime de wasm no es pequeño, y el arranque y la ejecución todavía dejan algo que desear
- Un modelo de seguridad unificado y multiplataforma es lo más destacado de wasm, y es algo que esperamos con mucha ilusión
:::

:::li cosmo
[cosmo](/es/mod/cosmo.md) está desarrollado por la legendaria ingeniera [Justine Tunney](https://justine.lol), un proyecto increíble y muy completo que ha surgido en los últimos años.

Se ha añadido hace poco un módulo con el mismo nombre:
- Integra algunas funciones para resolver problemas habituales al usar el sistema cosmo
- Descarga automática, y ofrece soluciones para la instalación global y de sistema de las aplicaciones cosmo
- Proporciona una aplicación TUI interactiva y completado de comandos

El ecosistema actual [cosmo](/es/mod/cosmo.md) ofrece más de 100 herramientas de software habituales.
:::

:::li Contenedores y tecnologías de aislamiento
Contenedores (docker, podman, bwrap) y chroot/proot:
- Esas herramientas y tecnologías son excelentes, pero solo se pueden usar en Linux
- Seguimos de cerca los contenedores sin root
- x-cmd ha demostrado la potencia de esas herramientas en los módulos
:::
::::

## Usa el módulo [x install](/es/install/.md) para elegir todos los métodos de instalación anteriores

1. Al principio, para reunir todos los scripts de instalación oficiales en forma `curl | sh` y así evitar buscar constantemente la web oficial del software correspondiente para copiar y pegar
2. Más adelante se planea unificar los nombres de todo el software habitual que estas herramientas pueden instalar (no todo), y luego integrarlo en el módulo install
3. Usa directamente `x install <software-name>` para instalar software
4. Durante la instalación se listan los métodos de instalación adecuados para el sistema actual, y el usuario elige el método apropiado
5. El trabajo es considerable y se está organizando poco a poco

## Lecturas adicionales

- Vista online e interactiva de todos los paquetes recogidos actualmente: [Lista interactiva de pkg](/es/pkg/.md)
- [install](/es/install/.md) para el catálogo unificado de software y los datos correspondientes
- [Enviar un nuevo pkg](/es/pkg/submit.md)

## FAQ

:::details Los objetivos centrales de x-cmd {open}
Mucha gente conoce x-cmd porque puede descargar cientos de herramientas de software, pero esa no es la esencia ni el objetivo central de x-cmd.

1. Proporcionar una biblioteca posix-shell pequeña y robusta que se pueda usar en la mayoría de los entornos posix-shell actuales
2. Sobre la base de 1, desarrollar algunas encapsulaciones ligeras de comandos tradicionales para mejorar la experiencia del usuario
3. Permitir que el usuario despliegue con un clic sus propios scripts de python/js o los de sus compañeros, resolviendo automáticamente los problemas de descarga y de dependencias

En los puntos 2 y 3 nos encontramos con binarios que faltaban y había que instalar. Las soluciones que había al arrancar el proyecto hace dos años:

1. Si una herramienta se puede resolver con scripts de shell y awk, escribir módulos que la sustituyan
2. Al principio se proporcionaron binarios compilados estáticamente, con el plan de seleccionar con cuidado 50 binarios potentes y representativos, para lo que se diseñó específicamente el módulo static-build
3. Al aumentar el número, y como static-build ya no cubría más necesidades, hubo que probar a desarrollar el módulo pkg hace dos años
:::

:::details Gestión de paquetes en Windows — scoop, winget, choco {open}
- Solo se puede usar en Windows
- x-cmd ha encapsulado los módulos correspondientes y ha añadido completado e interfaz TUI
:::

:::details Resumen {open}
1. El objetivo de x-cmd pkg es ofrecer seguridad oficial y revisión de las fuentes, y facilitar la instalación de software binario de forma transparente (github, npm)
   - x-cmd no quería hacer gestión de paquetes en un principio, pero como necesita instalar herramientas en entornos mínimos con la mínima invasión (depende solo de un entorno de comandos posix mínimo y básico), pkg se diseñó con ese objetivo
   - x-cmd/pkg nunca pensó en sustituir ninguna herramienta de gestión de paquetes de terceros existente, y menos aún las de gestión de paquetes del sistema
   - x-cmd pkg ya tiene 500 programas de software, aunque sigue planeando aumentarlo, no pretende convertirse en una herramienta de gestión de paquetes de propósito general: solo ofrece paquetes que encajan con los escenarios y las necesidades de los usuarios de x-cmd
   - Ahora pkg tiene otro objetivo: dar más impulso desde el software de código abierto al módulo LLM de x-cmd
2. La esencia técnica de x-cmd es un montón de bibliotecas de shell, así que usa la forma `x <mod>` para encapsular y mejorar las herramientas de gestión de paquetes existentes, por ejemplo añadiendo la consulta y la interacción con la información de paquetes local y remota, usando inteligencia de seguridad de código abierto (osv, kve, shodan) y herramientas (osv-scanner, grype) para prevenir vulnerabilidades, configurando el proxy rápidamente y cambiando de espejo:
   - Gestión de paquetes del sistema: [apt](/es/mod/apt.md), [yum](/es/mod/yum.md), [dnf](/es/mod/dnf.md), [pacman](/es/mod/pacman.md) ...
   - Gestión de herramientas de desarrollo: [asdf](/es/mod/asdf.md)
   - Gestión de paquetes de terceros: [brew](/es/mod/brew.md), [scoop](/es/mod/scoop.md)
   - Sistema wasm: [wasmer](/es/pkg/wasmer.md), [wasmedge](/es/pkg/wasmedge.md), [wasmtime](/es/pkg/wasmtime.md), etc.
   - Sistema [cosmo](/es/mod/cosmo.md)
3. [install](/es/install/.md):
   - Al principio, para reunir todos los scripts de instalación oficiales en forma `curl | sh`
   - Ahora se planea unificar los nombres de todo el software habitual que estas herramientas pueden instalar e integrarlo en el módulo install
:::
