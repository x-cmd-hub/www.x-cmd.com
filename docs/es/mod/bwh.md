---
url: /es/mod/bwh.md
---
# x bwh

Gestione sus servidores VPS de BandwagonHost desde la línea de comandos.
## Introducción



El módulo bwh es un módulo CLI de BandwagonHost que el equipo de x-cmd encapsuló con Shell y AWK a partir de la API de BandwagonHost. Su objetivo es gestionar servidores VPS de la plataforma BandwagonHost de forma ligera y eficiente.



## Funciones principales


- Como uno de los módulos de x-cmd, el módulo bwh ofrece una funcionalidad completa y lista para usar, además de un completado de línea de comandos amable.
- El módulo bwh sigue en el diseño de sus comandos la filosofía de diseño de la CLI de x-cmd, lo que mantiene la coherencia con las demás CLI de x-cmd.
- Gracias al sistema TUI de x-cmd, ofrece una interfaz de interacción en la línea de comandos consistente y fácil de usar.
- El módulo filtra e integra la información devuelta y la convierte en una presentación más legible, lo que mejora la experiencia del usuario.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x bwh current](/es/mod/bwh/current.md) | Ver o modificar la configuración actual del VPS. |
| [x bwh --cfg](/es/mod/bwh/--cfg.md) | Gestione el archivo de configuración. |
| [x bwh sshkey](/es/mod/bwh/sshkey.md) | Gestione las claves SSH de su VPS. |
| [x bwh iso](/es/mod/bwh/iso.md) | Gestione las imágenes ISO de su VPS. |
| [x bwh privateip](/es/mod/bwh/privateip.md) | Gestione las direcciones IP privadas de su VPS. |
| [x bwh info](/es/mod/bwh/info.md) | Ver información detallada sobre su VPS. |
| [x bwh start](/es/mod/bwh/start.md) | Inicia la VPS. |
| [x bwh stop](/es/mod/bwh/stop.md) | Detiene la VPS. |
| [x bwh restart](/es/mod/bwh/restart.md) | Reinicia la VPS. |
| [x bwh kill](/es/mod/bwh/kill.md) | Fuerza la detención de una VPS que no responde.  ¡Úselo con cuidado! |
| [x bwh unsuspend](/es/mod/bwh/unsuspend.md) | Reactiva una VPS suspendida por una infracción de las políticas. Requiere el `record_id`. |
| [x bwh clonefromexternalserver](/es/mod/bwh/clonefromexternalserver.md) | Clona un servidor desde un origen externo. |
| [x bwh sethostname](/es/mod/bwh/sethostname.md) | Establece un nuevo nombre de host para su VPS. |
| [x bwh setptr](/es/mod/bwh/setptr.md) | Establece un nuevo registro PTR (DNS inverso) para la dirección IP de su VPS. |
| [x bwh resetrootpassword](/es/mod/bwh/resetrootpassword.md) | Genera y establece una nueva contraseña de root para su VPS. |
| [x bwh reinstall](/es/mod/bwh/reinstall.md) | Reinstala el sistema operativo en su VPS. |
| [x bwh sh](/es/mod/bwh/sh.md) | Ejecuta comandos o scripts de shell en tu VPS. |
| [x bwh snapshot](/es/mod/bwh/snapshot.md) | Gestione las instantáneas de su VPS. |
| [x bwh backup](/es/mod/bwh/backup.md) | Gestione las copias de seguridad de su VPS. |
| [x bwh migrate](/es/mod/bwh/migrate.md) | Migra tu VPS a una ubicación diferente. |
| [x bwh policyviolation](/es/mod/bwh/policyviolation.md) | Gestiona las infracciones de las políticas. |
