---
url: /es/mod/winget.md
---
# x winget

Invocar el instalador winget desde la línea de comandos en terminales WSL2 o Git Bash para instalar, actualizar y gestionar rápidamente paquetes de Windows

## Ejemplos

Listar todo el software instalado

```sh
x winget ls
```

Instalar 7zip usando winget

```sh
x winget install 7zip
```

Establecer la fuente de imagen como el espejo nacional de China

```sh
x winget mirror set ustc
```

Establecer los parámetros del servidor proxy en 127.0.0.1:8080

```sh
x winget proxy use 127.0.0.1:8080
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x winget mirror](/es/mod/winget/mirror.md) | Gestionar la fuente espejo de winget |
| [x winget install](/es/mod/winget/install.md) | Instalar la aplicación especificada |
| [x winget proxy](/es/mod/winget/proxy.md) | Mostrar o cambiar el proxy actual que usa winget |
| [x winget ls](/es/mod/winget/ls.md) | Listar el software instalado |
| [x winget la](/es/mod/winget/la.md) | Listar el software instalable |
| [x winget ddgo](/es/mod/winget/ddgo.md) | Usar DuckDuckGo para buscar información relevante en learn.microsoft.com y github.com/microsoft/winget-pkgs |
| [x winget ddgoai](/es/mod/winget/ddgoai.md) | Usar DuckDuckGo y el módulo de IA para resumir y filtrar información relevante de learn.microsoft.com y github.com/microsoft/winget-pkgs |
| [x winget --](/es/mod/winget/--.md) | Ejecutar el comando nativo de winget |
