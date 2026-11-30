---
url: /es/pkg/diff-install-method.md
---

# x-cmd pkg

## La intención original de x-cmd pkg

1. Francamente, no quería desarrollar un gestor de paquetes porque es una tarea demasiado pesada. Sin embargo, pensando en la experiencia de uso -- un mod tiene que funcionar de forma ligera en las distintas shells posix y en distintas regiones, así que reinventar la rueda es la única opción.
2. El objetivo más importante de x-cmd pkg es dar soporte a los mods -- las distintas necesidades de desarrollo, mantenimiento y pruebas que representan los distintos módulos de x-cmd.
3. Basándose en 1 y 2, el objetivo de pkg siempre ha sido muy pequeño (desde otro punto de vista, bastante poco glorioso):
    - Originalmente se pensaba ofrecer solo los 20 paquetes más usados, y luego se creyó que con 100 bastaría.
    - Al principio se planeaba ofrecer solo los paquetes que ocuparan menos de 1MB una vez comprimidos con xz; después se amplió a 5MB y, a regañadientes, se aceptó llegar a 30MB.
4. Sin embargo, de principio a fin creemos que cualquier paquete que ofrezca x-cmd tiene que ser de alta calidad y cumplir estos requisitos:
    - Todos deberían admitir Linux/Mac/Windows a la vez (más adelante también FreeBSD/OpenBSD/NetBSD).
    - Ofrecer la última versión -- no dejarse atrás las funciones más potentes; ofrecer varias versiones estables --, para cubrir las combinaciones extrañas que pueden darse en la realidad, en las instalaciones de los clientes.
    - Lo más importante: seguro, de origen claro y fiable.
    - Insistimos en escribir una recomendación para cada paquete y aportar demostraciones correspondientes -- para bajar el listón de uso de los paquetes nuevos, que empieces a usarlos más rápido y que las buenas obras brillen.
5. Ahora son 536 y todavía queda una lista de pendientes considerable:
    - El mundo es demasiado maravilloso y nuestros usuarios demasiado curiosos -- aunque sea mucho trabajo, bien merece la pena, ¿no?
    - Ahora bien, los recursos de desarrollo actuales de x-cmd son limitados. Por eso puede haber problemas en alguna de las etapas; si encuentras alguno, puedes enviar un [issue](https://github.com/x-cmd/x-cmd/issues) -- lo atenderemos lo antes posible.

## Lo que el sistema x-cmd pkg no va a hacer

1. x-cmd/pkg no será compatible con archivos de configuración de gestores existentes como `.nvmrc`:
    - Los recursos de desarrollo son limitados.
    - Hemos visto que asdf lo resuelve bien, así que lo dejamos en manos de asdf -- x-cmd ofrece el módulo asdf, un método de instalación de un clic para asdf (x-cmd resuelve automáticamente la dependencia de git de asdf) y algunas mejoras de TUI para que puedas usar asdf mejor.
2. x-cmd/pkg no se convertirá en un gestor de paquetes de todo el sistema:
    - Bajo mi punto de vista, lo más importante y costoso de una distribución de sistema operativo es el sistema de paquetes de software -- al final, lo que el usuario necesita es el valor que aporta el software.
    - Una distribución de sistema operativo seria hace muchas pruebas sobre su sistema de paquetes e incluso puede llegar a plantearse la compatibilidad con el hardware.
    - Muchas de esas consideraciones quedan sin duda fuera del alcance de x-cmd.
    - Este trabajo no es el valor central de x-cmd -- x-cmd es solo un pequeño elfo de scripts feliz, que ayuda al usuario a llevar el poder de los scripts al entorno que necesita.
    - Por eso, desde el principio, llevamos pensando en cómo integrar mejor gestores como apt/dnf/apk/brew/asdf/scoop/winget/choco y ofrecer algunas interacciones y empaquetados de módulos para que su comportamiento parezca lo más coherente posible.
3. x-cmd/pkg no se convertirá en un gestor de software de escritorio:
    - La carga de trabajo es demasiado grande.
    - Además del gestor de paquetes del sistema, también están flatpak/snap/appimage.

## Así lo usamos, como desarrollador pero también usuario feliz

1. Uso `x jq`, `x yq`, `x tmux` sin pensarlo; nunca me preocupo de si el software correspondiente está instalado o no.
2. Si quiero mantener un proyecto de node, puedo usar `x nvm` o `x asdf`.
3. Para instalar software de uso habitual, uso `x install brew` para instalar brew, o `x install docker`, o `x install sdkman`.
4. En Debian/Ubuntu, si me encuentro con una cadena de compilación o con software a nivel de sistema, uso `x apt` para encontrar el software correspondiente, lo selecciono y confirmo la instalación con un clic; en otros sistemas (la familia RedHat o la familia Alpine) ocurre lo mismo.
5. Uso `x scoop` o `x asdf` para explorar software nuevo.

## asdf de terceros y scoop/choco son buenas opciones

1. [asdf](/es/mod/asdf.md) trae una gran cantidad de paquetes de la comunidad, los hemos contado, casi 900. Es una comunidad muy viva; x-cmd pkg sigue en cambio el modelo de que el usuario presenta una demanda, x-cmd la revisa, escribe el empaquetado y la integra, lo cual es bastante más conservador y por eso el número es naturalmente menor.
2. [scoop](/es/mod/scoop.md) integra paquetes de software de distintas áreas en Windows; más importante aún, la mayoría del software de scoop se puede instalar y usar sin privilegios.
3. [choco](/es/mod/choco.md) es el gestor de paquetes de los sistemas Windows. También es el primer gestor de software de Windows que usé. Tiene una gran cantidad de paquetes de software.

## Gestores de paquetes de todo el sistema

1. [apt](/es/mod/apt.md) es el gestor de paquetes de los sistemas Debian/Ubuntu.
2. [pacman](/es/mod/pacman.md) es el gestor de paquetes de los sistemas Alpine.
3. [dnf](/es/mod/dnf.md) es el gestor de paquetes de los sistemas Fedora.
4. [apk](/es/mod/apk.md) es el gestor de paquetes de los sistemas Alpine.
5. [brew](/es/mod/brew.md) es el gestor de paquetes de los sistemas Mac.
6. [winget](/es/mod/winget.md) es el gestor de paquetes de los sistemas Windows.
