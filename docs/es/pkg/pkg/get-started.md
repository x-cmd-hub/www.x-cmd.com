---
url: /es/pkg/get-started.md
---

# X-CMD Package: guía rápida

## Propósito

El sistema X-CMD pkg se creó para resolver los siguientes problemas:

1. Dar a los módulos de X-CMD soporte de herramientas binarias seguro, fiable y eficiente
2. Ofrecer a los ingenieros sin privilegios (acceso root) una descarga e instalación ligera de herramientas binarias
3. Garantizar la disponibilidad para los usuarios de China continental -- con soluciones específicas de alojamiento y aceleración

## Módulo `env`

Durante la implementación, colocamos buena parte de la lógica de gestión e instalación de paquetes en el módulo `pkg`. Además, hemos introducido muchas funciones en `pkg`. Por ejemplo, el concepto de `sphere` (pkgsphere, inspirado en la Biosfera II) permite instalar `pkg` en distintas `spheres`.
<br>Puedes activar el entorno `sphere` que necesites según tu trabajo -- esta función tendrá mejor soporte en próximos módulos como [`ws`](/es/mod/ws.md).

**El módulo `pkg` es relativamente complejo -- por eso introdujimos el módulo [env](/es/mod/env.md), que tiene una interfaz y unos conceptos más sencillos:**

<div style="white-space: nowrap;">

| Descripción | Comando |
|-------------|---------|
| Ver de forma interactiva los paquetes instalables | [x env](/es/mod/env.md) |
| Ver los paquetes ya instalados | [x env ls](/es/mod/env/ls.md) |
| Instalar un paquete | [x env use](/es/mod/env/use.md) &lt;package> |
| Desinstalar un paquete<br>Recuperar espacio | [x env unuse](/es/mod/env/unuse.md) &lt;package> <br> [x env gc](/es/mod/env/gc.md) &lt;package> |
| Instalar y usar un paquete solo en la shell actual | [x env try](/es/mod/env/try.md) &lt;package> <br> [x env untry](/es/mod/env/untry.md) &lt;package> |

</div>

## Uso general

Para los paquetes de uso habitual, por ejemplo [jq](/es/pkg/jq.md) :

1. **Uso directo** : Ejecutar directamente con `x jq`
2. **Instalación global** : Tras `x env use jq`, usar el comando `jq`
3. **Instalación temporal** : Tras `x env try jq`, usar el comando `jq` (modificando la variable de entorno PATH de la sesión actual para que tenga efecto en la shell en curso)

## Instrucciones de uso

1. En general no necesitas `env` ni `pkg` para instalar software; basta con usar `x <package_name>`, y x-cmd **descargará el paquete bajo demanda** y lo ejecutará directamente. <br> **Pero ten en cuenta que esto no instala el software**, es decir, no podrás usarlo directamente como `<package_name>`. En este modo el software solo se puede invocar con `x <package_name>`, <u>un modo cómodo que no contamina tu entorno</u>.
2. También puedes optar por instalar el software. Tomando jq como ejemplo, `x env try jq` instala `jq` en el entorno actual, de modo que puedes usar `jq` como `<package_name>`. El software instalado así modifica las variables de entorno de la shell actual, pero no afecta a otras shells.
3. La instalación global con `x env use jq` añade el binario de `jq` al directorio bin de x-cmd (este directorio se agrega automáticamente a `$PATH` cuando se carga x-cmd), así que en ese momento otras shells también pueden usarlo.

En el caso 3 anterior hay muy pocas excepciones -- el software que necesita variables de entorno después de instalarse <u>tiene además requisitos de variables de entorno</u>.
<br>Por ejemplo, las primeras versiones del entorno Java exigían definir `JAVA_HOME`.
<br>En ese momento, solo la shell actual (la que ejecutó `x env use`) y las shells que arranquen después cargarán las variables de entorno correspondientes; el resto de shells solo notarán que existe el binario de Java, pero no tendrán `JAVA_HOME` configurado. En ese caso puedes reiniciar la shell correspondiente o usar `x env boot java`.

El proceso de diseño descrito es complejo, pero es inevitable. Para la mayoría de la gente basta con usar `x <package_name>`. Quienes necesiten gestionar varias versiones de varios programas, y además esos programas tengan requisitos de variables de entorno (no son muchos), verán que x-cmd aborda el asunto como es debido: lo pone sobre la mesa y lo resuelve en parte de la forma más eficiente y clara. La complejidad restante (flexibilidad), que requiere personalización y decisiones por tu parte, sigue en tus manos.

---

**Para algunos `pkg` incluso ofrecemos módulos con el mismo nombre para mejorarlos:**

- Por ejemplo, hace poco planeamos mejorar jq con IA, así que ofrecemos el módulo [jq](/es/mod/jq.md).
- Puedes llamar al módulo jq directamente con `x jq`: usará el sistema pkg de x-cmd para descargar el paquete jq bajo demanda y añadirá mejoras sobre el binario de jq, aprovechando las capacidades de x-cmd.
- Si prefieres llamar al jq nativo, basta con instalar el paquete y usar `jq` directamente. Si hace falta la instalación:
    - Puedes usar `x env use jq` o `x env try jq`
    - O usar [`x install jq`](/es/install/jq.md): x-cmd hará lo posible por ayudarte a encontrar el método de instalación más adecuado con el módulo [install](/es/mod/install.md).
