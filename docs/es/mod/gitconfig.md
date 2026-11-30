---
url: /es/mod/gitconfig.md
---
# x gitconfig

Gestión de la configuración de Git
## Introducción



Gestiona la configuración de Git de un proyecto con archivos YAML declarativos: una solución lista para usar para administrar el archivo `.git/config` del proyecto.



## Uso


1. Crea en la raíz del proyecto un archivo de configuración declarativo llamado `.x-cmd/git/config.yml`.
2. Escribe la configuración de Git. Ofrecemos dos maneras de escribir la configuración, y estos son los ejemplos de código:
```yml
# 1. Usa `.` para las relaciones jerárquicas.
core.editor: vim
# 2. Usa objetos anidados.
core:
  editor: vim
```
3. Ejecuta el comando para aplicar los cambios: `x gitconfig apply`



## Combínalo con el módulo theme para avisar de los cambios



El módulo [theme](/es/mod/theme.md) compara las fechas de modificación de los archivos de configuración del directorio del proyecto. Inserta avisos de cambio en el prompt para recordarte que apliques la configuración cuando haga falta.


```ansi
[90mGit configure modified. Run `x gitconfig apply`[0m
[35m~/project[0m [34m(main)[0m [32m$[0m
```



## Configurar después de clonar el repositorio



Cuando clones un proyecto con `x git clone`, `x gh cl`, `x gt cl` u otros comandos CLI de la serie git de x-cmd, se dispara un `apply` que aplica la configuración.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gitconfig apply](/es/mod/gitconfig/apply.md) | aplicar un yml de configuración de git |
