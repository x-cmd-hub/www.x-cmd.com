---
url: /es/mod/githook.md
---
# x githook

Gestión de Git Hooks
## Introducción



Usa archivos de configuración YAML declarativos para administrar los Git Hooks de tu proyecto.



Git Hooks: son scripts personalizados que puedes definir para que se ejecuten durante las operaciones de Git, por ejemplo para comprobar el estilo del código o el formato de los datos antes de hacer un commit.



Mientras desarrollábamos el módulo [gitconfig](/es/mod/gitconfig.md) nos dimos cuenta de que la forma de administrar los Git Hooks cambia de un ecosistema de lenguaje a otro. Por ejemplo, Node.js tiene Husky y Python tiene pre-commit, y estas herramientas suelen depender del runtime del lenguaje, con configuración y formas de uso distintas.



En ese contexto, separamos la administración de los Git Hooks del módulo gitconfig y creamos el módulo githook. Este módulo busca ofrecer una forma más universal y cómoda de administrar los Git Hooks, con una herramienta lista para usar y sin necesidad de descargar paquetes adicionales.



## Uso


1. Crea en la raíz del proyecto un archivo de configuración declarativo llamado `.x-cmd/git/hook.yml`.
2. Escribe en el archivo de configuración los comandos de los Git Hooks. Por ejemplo:
```yml
pre-commit: echo "pre-commit"
post-commit: |
  echo "post-commit-1"
  echo "post-commit-2"
```
3. Ejecuta el comando para aplicar los cambios: `x githook apply`



## `apply` automático de la configuración



Después de ejecutar `x githook apply` o `x gitconfig apply` por primera vez en tu proyecto, si cambias la configuración de los hooks, esta se actualiza automáticamente comparando las fechas de modificación de los archivos antes de disparar el hook.



:::info

Por razones de eficiencia, x-cmd no se carga en el entorno de ejecución de los hooks.



Si quieres usar `x` en el entorno del hook, puedes cargarlo así:
```yml
pre-commit: |
  . "$HOME/.x-cmd.root/X"
  x cowsay "pre-commit"
```

:::



## Configurar después de clonar el repositorio



Cuando clones un proyecto con `x git clone`, `x gh cl`, `x gt cl` u otros comandos CLI de la serie git de x-cmd, se dispara un `apply` que aplica la configuración.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x githook apply](/es/mod/githook/apply.md) | Aplicar un archivo de configuración yml |
| [x githook clear](/es/mod/githook/clear.md) | Borrar los archivos de hooks y anular la configuración |
