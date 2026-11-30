---
url: /es/mod/hash/cookbook-2.md
---

# ¿Es MD5 seguro?

En el ámbito de la seguridad de la información, el almacenamiento y la protección de las contraseñas constituye una cuestión central. MD5 (Message-Digest Algorithm 5), como función hash ampliamente usada, es con frecuencia tema de debate sobre su seguridad: "¿Es MD5 seguro?". Esta pregunta no tiene una respuesta simple de "sí" o "no"; depende del escenario de aplicación concreto y del método de implementación. Este artículo analiza la seguridad de MD5 y explora las prácticas más seguras que deberíamos adoptar hoy para el almacenamiento de contraseñas y la verificación de integridad de datos.

## TLDR

1.  Para escenarios de digest de información, todavía tiene su utilidad (pero ten en cuenta el riesgo de colisión; no es apto para escenarios de alta seguridad).
2.  Para el almacenamiento de contraseñas: inseguro.
3.  Para la prevención de manipulación: vulnerable a las colisiones de hash, inseguro.

## La naturaleza y las limitaciones de MD5

MD5 es una función hash criptográfica que toma una entrada de longitud arbitraria (como una contraseña o un archivo) y produce una salida de longitud fija (128 bits, normalmente representada como una cadena hexadecimal de 32 caracteres), conocida como valor hash o resumen de mensaje. MD5 se diseñó originalmente para verificar la integridad de los datos, es decir, para comparar el valor MD5 de un archivo y confirmar si ha sido manipulado durante la transmisión.

**Características de MD5:**
1.  **Función unidireccional:** Teóricamente, es imposible derivar la entrada original a partir del valor hash.
2.  **Longitud de salida fija:** Independientemente de la longitud de la entrada, el valor hash de salida tiene siempre la misma longitud.
3.  **Efecto avalancha:** Incluso un cambio mínimo en la entrada original produce un valor hash radicalmente distinto.
4.  **Cálculo rápido:** MD5 es muy eficiente en cálculo.

Sin embargo, la "rapidez" y el "carácter unidireccional" de MD5 se convierten, paradójicamente, en vulnerabilidades de seguridad en los escenarios de almacenamiento de contraseñas.

## MD5 para almacenar contraseñas: por qué ya no se recomienda

En tiempos pasados, MD5 se usaba ampliamente para almacenar contraseñas por su propiedad unidireccional. Los desarrolladores creían que, guardando solo el hash MD5 de una contraseña, los atacantes no podrían obtener directamente las contraseñas de los usuarios ni siquiera si la base de datos se filtraba. Sin embargo, con los avances en potencia de cálculo y en técnicas de ataque, MD5 ya no se considera un algoritmo de hash de contraseñas seguro, especialmente sin medidas de protección adicionales.

**La razón principal está en el "ataque con tabla arcoíris":**

Una tabla arcoíris es una tabla precalculada de valores hash y sus correspondientes entradas originales (las contraseñas). Como el cálculo de MD5 es muy rápido, los atacantes pueden generar de antemano una base de datos enorme con contraseñas comunes y sus valores MD5. Una vez que consiguen valores MD5 filtrados, pueden encontrar la contraseña original correspondiente simplemente consultando la tabla arcoíris, sin necesidad de cálculos complejos.

Por ejemplo, si tu contraseña es "password123", su valor hash MD5 es `202cb962ac59075b964b07152d234b70`. Un atacante solo necesita consultar ese valor en una tabla arcoíris para encontrar rápidamente la contraseña original correspondiente.

### "Salting": el primer paso para reforzar la seguridad del hash de contraseñas

Para contrarrestar los ataques con tabla arcoíris se introdujo el concepto de "salting" (salado).

**¿Qué es una "sal"?**
Una "sal" es una cadena generada al azar que se combina con la contraseña original del usuario (normalmente por concatenación) antes de calcular el hash. El valor de sal es único para cada usuario y suele guardarse junto al valor hash en la base de datos (la sal se guarda en texto plano, porque su propósito es aumentar la complejidad del hash, no mantenerla en secreto).

**¿Cómo contrarresta el salting a las tablas arcoíris?**
Al añadir sal, incluso si dos usuarios establecen la misma contraseña, sus valores de sal distintos producen valores hash finales completamente diferentes. Esto significa que los atacantes ya no pueden usar una única tabla arcoíris genérica para descifrar todas las contraseñas. Tendrían que generar una tabla arcoíris distinta para cada valor de sal único, lo que aumenta mucho el coste computacional y los requisitos de almacenamiento del ataque, haciéndolo impracticable.

**Ejemplo:**
*   Contraseña del usuario A: "password123", sal: "abcde" -> MD5("password123abcde") -> Valor hash A
*   Contraseña del usuario B: "password123", sal: "fghij" -> MD5("password123fghij") -> Valor hash B

El valor hash A y el valor hash B serán completamente distintos.

### Algoritmos de hash de contraseñas más seguros: funciones de hash lentas

Aunque el salting contrarresta eficazmente las tablas arcoíris, la velocidad inherente de MD5 sigue siendo una debilidad. Los atacantes todavía pueden descifrar hashes MD5 con sal mediante ataques de fuerza bruta (probar contraseñas una a una y calcular sus valores hash). Como el cálculo de MD5 es rápido, un atacante puede probar miles de millones de combinaciones de contraseñas por segundo.

Para abordar este problema, el almacenamiento moderno de contraseñas recomienda usar "funciones de hash lentas", también conocidas como "funciones de hash adaptativas" o "funciones de derivación de claves" (KDF). Estos algoritmos están diseñados para consumir intencionadamente más recursos computacionales (tiempo de CPU, memoria), lo que frena de forma notable los ataques de fuerza bruta.

**Algoritmos de hash lento habituales:**
1.  **bcrypt:** Basado en el algoritmo de cifrado Blowfish, controla el número de iteraciones mediante un "factor de trabajo" o "factor de coste", que puede ajustarse dinámicamente según el rendimiento del hardware para mantener un tiempo de cálculo concreto.
2.  **scrypt:** Además de consumir CPU, también aumenta el consumo de memoria, lo que hace más difícil los ataques paralelos a gran escala con hardware especializado (como las GPUs).
3.  **Argon2:** Ganador del Password Hashing Competition (PHC) de 2015, ofrece mayor seguridad y flexibilidad, y permite configurar el tiempo de CPU, la memoria y el paralelismo.

Todos estos algoritmos incorporan mecanismos de sal integrados y permiten ajustar su "lentitud" configurando el número de iteraciones o el consumo de memoria, de modo que se adaptan a los avances futuros de la potencia de cálculo.

### Tras una filtración de la base de datos, ¿qué sentido tiene descifrar las contraseñas?

Alguien podría preguntar: "Si la base de datos ya está comprometida y la información ya se ha filtrado, ¿para qué descifrar las contraseñas?". La pregunta es importante porque el daño que causan las contraseñas descifradas va mucho más allá de la filtración inicial:

1.  **Acceso a sitios web legítimos:** Una vez descifradas las contraseñas, los atacantes pueden usarlas directamente para entrar en el sitio comprometido, obtener información personal de los usuarios, realizar operaciones ilícitas o incluso suplantar a los usuarios.
2.  **Ataques de "credential stuffing":** Es uno de los ataques posteriores más habituales. Muchos usuarios tienen la costumbre de usar la misma contraseña o contraseñas similares en distintos sitios web. Los atacantes toman los nombres de usuario y las contraseñas descifradas en un sitio (Sitio A) e intentan iniciar sesión en otros (Sitio B, Sitio C, etc.). Debido a lo extendida que está la reutilización de contraseñas, la tasa de éxito de estos ataques es muy alta y puede acabar con el control de cuentas en varias plataformas.
3.  **Robo de identidad:** Combinado con otra información filtrada (como el nombre, el correo electrónico o el teléfono), las contraseñas descifradas ayudan a los atacantes a construir un perfil de usuario más completo, lo que permite un robo de identidad más profundo o fraude.

### Estrategias de defensa completas

Para maximizar la seguridad de las contraseñas de los usuarios, tanto los desarrolladores como los usuarios deberían adoptar una estrategia de defensa en varias capas:

**Para los desarrolladores:**
1.  **Usar algoritmos de hash lentos modernos:** Abandonar algoritmos de hash rápidos como MD5 y SHA-1, y pasar a bcrypt, scrypt o Argon2.
2.  **Forzar el salting:** Asegurarse de que se genera un valor de sal aleatorio, único y suficientemente largo para cada usuario, y que se guarda junto al valor hash.
3.  **Ajustar el número de iteraciones o el factor de trabajo:** Evaluar y ajustar con regularidad el número de iteraciones o el factor de trabajo del algoritmo de hash según el rendimiento del servidor y los requisitos de seguridad, manteniendo el tiempo de cálculo dentro de un rango aceptable (por ejemplo, unos 200-500 milisegundos por cálculo de hash).
4.  **Implementar la autenticación multifactor (MFA):** Ofrecer a los usuarios opciones de MFA como códigos de verificación por SMS, TOTP (por ejemplo, Google Authenticator) o claves de hardware. Aunque las contraseñas se descifren, la MFA puede impedir de forma eficaz los inicios de sesión no autorizados.
5.  **Limitar los intentos de inicio de sesión:** Prevenir los ataques de fuerza bruta y de credential stuffing.
6.  **Auditorías de seguridad periódicas:** Realizar escaneos de vulnerabilidades y pruebas de penetración sobre el sistema.

**Para los usuarios:**
1.  **Usar contraseñas únicas y complejas:** Asigna para cada servicio en línea importante una contraseña distinta, suficientemente larga y compleja, con mayúsculas y minúsculas, números y símbolos.
2.  **Activar la autenticación multifactor (MFA):** Cuando un sitio web ofrezca opciones de MFA, asegúrate de activarlas. Es una de las formas más eficaz de evitar el robo de cuentas.
3.  **Usar un gestor de contraseñas:** Los gestores de contraseñas ayudan a generar y guardar contraseñas complejas y únicas, reduciendo en gran medida el riesgo de reutilización de contraseñas.
4.  **Desconfiar de los ataques de phishing:** No hagas clic en enlaces sospechosos ni introduzcas contraseñas en sitios web desconocidos.

## Prevención de manipulación -- colisiones de hash: ¿por qué MD5 ya no es fiable?

MD5 se usaba al principio sobre todo para verificar la integridad de los datos. Por ejemplo, al descargar software o archivos, se proporcionaba una suma de comprobación MD5. Los usuarios podían calcular el valor MD5 del archivo descargado y compararlo con la suma oficial para confirmar si el archivo había sido manipulado durante la transmisión. Este mecanismo se apoya en la "resistencia a colisiones" de la función hash, es decir, en que es extremadamente difícil encontrar dos entradas distintas que produzcan el mismo valor hash.

Sin embargo, esta propiedad de MD5 fue rota en 2004 por el equipo de criptógrafos chinos del profesor Xiaoyun Wang, y después aparecieron ataques más prácticos de "colisión de prefijo elegido".

### La aplicación de MD5 en la prevención de manipulación cotidiana (y por qué falló)

Tomemos un escenario habitual: quieres descargar un archivo importante, como una imagen de sistema Linux de 1 GB (un archivo ISO) para instalar un sistema operativo.

**En el pasado (cuando MD5 se consideraba seguro), el proceso de prevención de manipulación era:**

1.  **Lanzamiento oficial:** El sitio web oficial de la distribución de Linux publicaba el archivo de imagen del sistema y proporcionaba además su valor hash MD5 (a menudo llamado suma MD5 o MD5sum). Ese valor MD5 era como una "huella digital" única de ese archivo concreto.
    *   Por ejemplo, el sitio oficial podría indicar:
        *   `Linux_Distro_v1.0.iso`
        *   `MD5: 202cb962ac59075b964b07152d234b70` (Este es un valor MD5 de ejemplo)

2.  **Descarga del usuario:** Te descargas el archivo de imagen de Linux de 1 GB desde el sitio web oficial.

3.  **Verificación del usuario:** Cuando termina la descarga, te preocupa que el archivo se haya manipulado durante el proceso (por ejemplo, que el sitio web hubiera sido hackeado, o que lo descargaras por una Wi-Fi pública insegura y el archivo hubiera sido modificado maliciosamente en tránsito). Para verificarlo usarías una herramienta (como el comando `certutil -hashfile` en Windows o el comando `md5sum` en Linux/macOS) para calcular el valor hash MD5 del archivo descargado.

4.  **Comparación de resultados:**
    *   Si el valor MD5 que calculaste **coincidía exactamente con el que ofrece el sitio oficial**, llegarías a la conclusión: "¡Genial! Mi archivo descargado está completo y nadie lo ha modificado; puedo usarlo con confianza".
    *   Si el valor MD5 que calculaste **no coincidía con el que ofrece el sitio oficial**, lo sabrías: "¡Vaya! Puede que el archivo se haya corrompido durante la descarga o que se haya manipulado maliciosamente. No puedo usar este archivo y necesito volver a descargarlo o buscar otra fuente".

**La intención detrás de este proceso era buena, y se apoyaba en el "efecto avalancha" y la "resistencia a colisiones" de MD5:**
*   **Efecto avalancha:** Aunque cambie un solo byte del contenido del archivo, el valor MD5 cambia drásticamente.
*   **Resistencia a colisiones (escenario ideal):** En teoría, encontrar dos archivos distintos que produzcan el mismo valor MD5 es extremadamente difícil, casi imposible.

### El problema de las colisiones de MD5: ¿por qué ya no es seguro?

Sin embargo, la "resistencia a colisiones" de MD5 fue rota en 2004 por el equipo de criptógrafos chinos del profesor Xiaoyun Wang. Esto significa que **los atacantes hoy pueden construir con relativa facilidad dos archivos completamente distintos que producen el mismo valor hash MD5, una "colisión"**.

**¿Qué significa esto para la prevención de manipulación?**

Imagina que un atacante quiere que te descargues una imagen de Linux con un virus, pero no quiere que lo descubras. Puede hacerlo así:

1.  **Preparar el archivo malicioso:** Primero, el atacante consigue el archivo de imagen de Linux limpio publicado por la fuente oficial.
2.  **Crear la colisión:** El atacante explota la vulnerabilidad de colisión de MD5 para fabricar con mucho cuidado un **archivo de imagen de Linux malicioso que contiene un virus**. Este archivo malicioso es completamente distinto en contenido del archivo limpio oficial, pero, milagro de los milagros, el atacante puede asegurarse de que el valor hash MD5 de este archivo malicioso **sea exactamente el mismo que el del archivo limpio oficial**.
3.  **Sustituir el archivo:** El atacante, por algún medio (por ejemplo, comprometiendo el sitio web oficial y sustituyendo el archivo al que apunta el enlace de descarga, o haciendo un "ataque de intermediario" en tu conexión de red insegura y sustituyendo el archivo en secreto durante la descarga), reemplaza el archivo limpio oficial por su archivo malicioso preparado.
4.  **El usuario queda engañado:** Cuando descargas ese archivo malicioso sustituido, sigues tu costumbre y calculas su valor MD5. Como el atacante lo ha diseñado con cuidado, el valor MD5 que calculas **coincide perfectamente con el que ofrece el sitio oficial**.
5.  **Consecuencias:** Crees por error que el archivo es seguro y no ha sido manipulado, y entonces instalas con confianza ese sistema operativo infectado con el virus, lo que acaba con tu equipo infectado, con datos robados o incluso convertida en parte de una botnet.

**En pocas palabras, el problema de las colisiones de MD5 es este:** Antes, cada archivo tenía una huella digital única, y comparando las huellas podías confirmar si un archivo había sido cambiado por otro. Ahora, un falsificador astuto puede crear dos archivos completamente distintos que **tienen huellas digitales idénticas**. Si solo compruebas la huella, no puedes distinguir el original de la imitación.

Por tanto, MD5 ya no es adecuado para escenarios de verificación de integridad de datos y de prevención de manipulación que exijan alta seguridad. Para esas aplicaciones se recomienda encarecidamente usar algoritmos de hash más seguros, como SHA-256, SHA-3 o BLAKE2, que hoy en día siguen considerándose dotados de resistencia a colisiones suficiente.
