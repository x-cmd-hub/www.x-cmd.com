---
url: /es/mod/hub.md
---
# x hub

`hub` es una herramienta de gestión de scripts propulsada por el servicio en la nube de x-cmd, diseñada para ayudar a los usuarios a crear un espacio personal en la nube para scripts.

Permite el almacenamiento seguro y cifrado de scripts en la nube, lo que facilita su acceso, ejecución y compartición entre dispositivos.


::: tip
Los agentes de IA pueden ejecutar directamente `x hub login` para obtener una URL de inicio de sesión y luego enviarla al usuario para que autorice en su navegador
:::

::: tip
Se requiere una cuenta de x-cmd hub para usar el módulo hub. Se admite el inicio de sesión mediante GitHub o WeChat.
:::


## Ejemplos

Iniciar sesión en la cuenta de Hub; los agentes de IA pueden ejecutar esto directamente y enviar la URL obtenida al usuario para la autorización

```sh
x hub login
```

Subir el archivo local example.txt a la nube me:example.txt y establecerlo como archivo público

```sh
x hub file put --public example.txt
```

Buscar en la base de conocimiento respuestas a una pregunta.

```sh
x hub rag ask "x-cmd 如何使用"
```

Subir un archivo local a la nube

```sh
x hub file put <local_path> <remote_path>
```

Descargar un archivo de la nube

```sh
x hub file get <remote_path>
```

Listar los archivos en el directorio de la nube especificado, por defecto la raíz

```sh
x hub file ls [<path>]
```

Ver el contenido del archivo en la nube

```sh
x hub file cat [<username>:]<path>
```

Crear un enlace para compartir un archivo

```sh
x hub share <remote_path>
```

Buscar en la base de conocimiento una pregunta

```sh
x hub rag ask <question>
```

Subir un archivo a la base de conocimiento personal

```sh
x hub rag upload <file>
```

Compilar un script en la nube a binario

```sh
x hub cc <file>
```

Ver la información de la cuenta y el uso del almacenamiento

```sh
x hub info
```

Hacer público un archivo

```sh
x hub access set --public <path>
```

Listar todas las plantillas de Skill disponibles

```sh
x hub site skill ls
```

Crear un sitio de IA usando una plantilla de Skill

```sh
x hub site create --skill <skillId> --title <title> <file>
```
## Introducción



El módulo hub ayuda a gestionar fácilmente el alojamiento de archivos en la nube mediante el servicio de nube de x-cmd y, combinado con el comando x de x-cmd, permite ejecutar scripts alojados en la nube.


- Doble cifrado de archivos para proteger la privacidad del usuario: ni siquiera el servidor puede acceder a los datos.
- Operaciones de archivos posix, pensadas para que quien ya conoce comandos como `ls/cat` pueda empezar enseguida.
- Soporte para compartir archivos: puedes compartir tus archivos de la nube con otras personas.



## Funciones habituales -- Gestión y compartición de archivos en la nube



hub toma como referencia el diseño de gestión de archivos de posix para implementar su funcionalidad de gestión de archivos.


1. **Operaciones de archivos al estilo de posix**: al heredar comandos como `ls/cat/rm`, puedes gestionar los archivos de la nube con ellos, de forma muy parecida a como gestionas los archivos locales.
2. **Subida y descarga de archivos**: con el comando `put/download` subes y descargas archivos de la nube. Además, la función `eput` permite subir archivos cifrados.
3. **Compartición de archivos más segura**: los archivos se transmiten cifrados durante todo el proceso y se descifran en el cliente después de la descarga. (Solo para archivos subidos con cifrado)
4. **Archivos con enlace**: una sintaxis de enlace propia que no obliga a subir los archivos al servidor de nube de x-cmd. El servidor de x-cmd solo registra en la nube la URL del archivo. Cuando hay que ejecutar el archivo, hub descarga automáticamente el correspondiente a partir de la URL y luego lo ejecuta.



## Garantizar la seguridad de los datos del usuario



En `x hub`, la seguridad de la información se centra sobre todo en la gestión de claves y en la seguridad de los archivos:


1. **Seguridad de los archivos**: cuando usas la función `eput`, x-cmd cifra tus archivos con cifrado de extremo a extremo antes de subirlos a la nube. En la nube de x-cmd nunca llega ningún archivo en texto plano sobre el usuario.
2. **Gestión de claves**: durante el proceso de cifrado de extremo a extremo, x-cmd genera un par de claves en el cliente y lo cifra antes de subirlo a la nube. Cuando cambias de dispositivo, puedes recoger directamente el par de claves cifrado de la nube de x-cmd y usarlo después de descifrarlo con una contraseña que introduces localmente.



> La primera vez que usas la función `eput`, x-cmd te guía para que introduzcas una contraseña que proteja tu clave. Después de cambiar de dispositivo no tienes que preocuparte por la transmisión de la clave original: basta con introducir la contraseña que estableciste para seguir gestionando tus archivos de la nube de x-cmd.



PD. Ten en cuenta, eso sí, que si olvidas la contraseña de la clave privada y además pierdes el archivo de clave privada en texto plano, tus archivos no se podrán descifrar. Así que procura recordar tu contraseña.



## Gestión de cuentas de x-cmd y mecanismo de nombres de usuario



hub también sirve para gestionar la información de la cuenta de x-cmd. x-cmd permite iniciar sesión con GitHub y con WeChat. La primera vez que inicias sesión creamos una cuenta automáticamente. Después de entrar ya puedes usar la gestión de archivos de la nube de hub.



hub tiene además su propio mecanismo de nombres de usuario. Puedes ver tu nombre de usuario con `account`. El nombre por defecto es `u-<user id>`. Si quieres cambiarlo, puedes hacerlo con `account rename`. El prefijo del nombre de usuario es siempre `u-`.



Para el usuario actual, x-cmd permite usar `me` en lugar del nombre de usuario. Por ejemplo, `file cat me:example.txt` te deja ver el contenido del archivo example.txt almacenado en la nube de x-cmd.



## Integración con x-cmd



hub está muy integrado con x-cmd. Con el comando `x` puedes ejecutar archivos de la nube usando el formato `<username|alias>:<file path>`. Por ejemplo, `x me:example.sh` ejecuta el archivo de nube example.sh.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hub file](/es/mod/hub/file.md) | Gestión de archivos — subir, descargar y ver archivos en la nube |
| [x hub share](/es/mod/hub/share.md) | Gestionar enlaces de compartición de archivos en la nube (por defecto, crear).

Cuando el nombre del archivo termina en .zip, el backend lo extrae automáticamente en una compartición de varios archivos; en caso contrario, se crea una compartición de un solo archivo. |
| [x hub rag](/es/mod/hub/rag.md) | Base de conocimiento RAG — buscar, subir y gestionar documentos personales de conocimiento |
| [x hub ai](/es/mod/hub/ai.md) | Servicios de chat con IA y de agentes |
| [x hub cc](/es/mod/hub/cc.md) | Compilar scripts en la nube en binarios (admite Go, Gop, Zig), descarga al directorio actual de forma predeterminada |
| [x hub login](/es/mod/hub/login.md) | Iniciar sesión / registrar cuenta |
| [x hub account](/es/mod/hub/account.md) | Gestión de la cuenta — ver información, renombrar, vincular, mejorar el plan |
| [x hub access](/es/mod/hub/access.md) | Control de acceso — establecer archivos como públicos o conceder acceso a usuarios específicos |
| [x hub org](/es/mod/hub/org.md) | Gestión de organizaciones — crear/eliminar organizaciones, gestionar miembros |
| [x hub keypair](/es/mod/hub/keypair.md) | Gestión de claves — generar, subir, descargar pares de claves de cifrado |
| [x hub site](/es/mod/hub/site.md) | Sitio de IA — consultar plantillas de Skill, crear y gestionar páginas web generadas por IA |
| [x hub logout](/es/mod/hub/logout.md) | Cerrar sesión, borrar el token y las claves locales |
| [x hub info](/es/mod/hub/info.md) | Ver la información de la cuenta (nombre, región, correo electrónico, plan, uso del almacenamiento) |
| [x hub bind](/es/mod/hub/bind.md) | Vincular el correo electrónico para notificaciones e inicio de sesión por correo |
| [x hub _advise](/es/mod/hub/_advise.md) | Comando solo para autocompletado, sin efecto cuando se invoca directamente |
