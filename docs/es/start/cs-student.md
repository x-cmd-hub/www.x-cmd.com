---
url: /es/start/cs-student.md
---

# Guía de introducción para aficionados a la informática

## Por qué usar la línea de comandos

::::ul
:::li Integrar capacidades dispares
Cuando durante mucho tiempo solo necesitas hacer una cosa, te basta con conocer la interfaz gráfica del programa en cuestión; pero cuando hay que atender varios asuntos:

Por ejemplo, durante el desarrollo, por motivos de prueba, tienes que apuntar el dominio en Alibaba Cloud DNS a un servidor de pruebas de Tencent Cloud. Puedes abrir dos páginas web por separado, iniciar sesión, localizar las páginas correspondientes y listo.

Pero si dominas la línea de comandos, puedes consultar la IP del servidor de pruebas con un comando, configurar la resolución del dominio con un segundo y comprobar con un tercero si la resolución está surtiendo efecto
:::

:::li Los comandos como código
Una vez escritos correctamente, en principio se pueden migrar a distintos entornos:

- Puedes combinar una serie de comandos en scripts
- Usando la analogía del Guante de Infinidad de Thanos: cada comando es una gema y el Guante de Infinidad es x-cmd. La diferencia es que x-cmd también te consigue las gemas automáticamente gracias a su gestor de paquetes integrado
:::
::::

## Por qué usar x-cmd

x-cmd es la condensación de la experiencia acumulada tras años de trabajo, con estos objetivos:

::::ul
:::li Respuesta rápida entre entornos
En distintas fases, los ingenieros tienen que responder con rapidez a necesidades de desarrollo, despliegue, depuración y operación en entornos muy distintos:

- **Sistemas distintos**: entorno de desarrollo en macOS, servidores Ubuntu, imágenes de contenedor alpine, entornos de demo en Windows
- **Shells distintas**: entorno de desarrollo con zsh, servidores con bash, muchos contenedores (tipo alpine) solo pueden usar ash
- **Entornos de contenedor**: los sistemas de contenedor suelen ir más recortados. Aunque lo mejor es mirar a través de los logs y las herramientas de observación de contenedores, los logs nunca bastan cuando algo falla, y a veces hace falta entrar en el contenedor a depurar
- **Sin red externa**: los servidores están en redes internas
- **Redes regionales distintas**: servidores en Alibaba Cloud China, entorno de desarrollo en AWS internacional
- **Entorno sin privilegios**: en los servidores de los clientes, cada cambio a nivel de sistema requiere revisarlo con cuidado; por ejemplo, que un `apt install` disparara actualizaciones de dependencias y provocara una caída tendría consecuencias inaceptables
:::

:::li Despliegue rápido de scripts
Algunos scripts tienen que desplegarse rápido en entornos distintos:

- Estos scripts son un «huesecillo de pollo» (jīlèi – chicken ribs: insípidos, pero tirarles sería desperdiciar algo útil). Pasar por un proceso de release desproporcionado tiene un coste de gestión alto, pero hace falta una forma de usarlos rápido en ordenadores distintos
- Aunque no parezca importante, en el momento crítico puede dar en el blanco y rematar de un golpe, como el «Flicking Finger Divine Skill» de Huang Yaoshi (tánzhǐ shéntōng)
- Además, tampoco se pueden hacer públicos
:::
::::

## Ahora, vamos a ello

Para la mejor experiencia se recomienda Linux/Mac; si usas Windows, se recomienda WSL. Con git-bash hay cierta pérdida de eficiencia.

```bash
# Instalar
eval "$(curl https://get.x-cmd.com)"
```

Dado que todo el mundo acaba de aterrizar en la línea de comandos, el tutorial se inclina hacia la interacción del usuario y aprovecha la IA para explorar todo lo posible.

## Uso básico

### Primero, un juego

Antes de empezar, juega un rato al Tetris:

```bash
x shtris
```

## Volviendo al tema — la gestión de paquetes de x-cmd

x-cmd usa shell y awk internamente para cumplir muchas funciones, pero muchas de ellas requieren paquetes de código abierto de terceros. Por eso x-cmd trae un gestor de paquetes con 536 herramientas de línea de comandos modernas y potentes. A diferencia de shtris, que usa shell, la mayoría de los paquetes son herramientas binarias.

Por ejemplo, herramientas de línea de comandos para comprobar el disco actual:

```bash
x yazi  # Gestor de archivos
x duf   # Comprobar el disco actual, reemplazo moderno de du
x dust  # Alternativa al du nativo del sistema para ver archivos
x smart # Consultar los datos del hardware del disco
```

Más referencias en [pkg](/es/pkg/.md)

## El objetivo principal del gestor de paquetes de x-cmd — instalar y gestionar motores de script rápido

x-cmd puede instalar, cambiar y gestionar runtimes de distintos lenguajes de desarrollo:

```bash
x env use node=v20.11.1
node -v

x env use node=v19.9.0
node -v
```

Esta herramienta no la inventó x-cmd; al desarrollar en Java se usaba sdkman para gestionarla, y al desarrollar con node/typescript se usaba nvm.

Sobre esa base, x-cmd puede ejecutar código rápidamente:

```bash
x python -c 'print("hello x-cmd")'

x node -e 'console.log("hello x-cmd")'
```

Para el uso diario, implementar funcionalidad en posix shell y awk no resulta cómodo; los motores de script habituales como python/js/lua son una mejor opción.

:::details Por qué x-cmd usa una implementación en sh/awk {open}
1. Tiempo de arranque mínimo — esa fue la razón para abandonar la implementación en node
2. Shell y awk existen en todos los entornos posix
3. Las implementaciones binarias son opacas durante el despliegue; los scripts en sh/awk pueden convertirse en manuales de referencia rápidos para los usuarios avanzados en la máquina de destino

x-cmd tuvo intentos tempranos con typescript/golang/rust/bash; por los motivos anteriores, superó muchas dificultades en sh/awk. La filosofía y el diseño de posix shell/awk definen la forma de x-cmd.
:::

## LLM

Durante la implementación de x-cmd, LLM apareció de repente como algo muy importante — LLM pasó a ser la gema más poderosa del Guante de Infinidad de x-cmd.

Los módulos de CLI de LLM públicos y de aplicaciones LLM locales se ofrecieron pronto, pero no se liberaron de inmediato porque estábamos pensando e intentando integrarlos, buscando el patrón de uso más adecuado para escenarios de línea de comandos.

Ahora se recomienda empezar por gemini pro, ya que la versión gratuita tiene menos restricciones. Consulta [gemini](/es/mod/gemini.md)

Hay que solicitar la access-key de gemini.

Configura gemini:

```bash
x gemini --cfg init
```

Prueba a chatear:

```bash
# Probar el chat
@gemini cómo ver la hora en la línea de comandos

# Probar co
, cuál es mi usuario actual
```
