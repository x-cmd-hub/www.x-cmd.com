---
url: /es/start/powershell.md
---

<h1 class="visually-hidden">PowerShell</h1>

## Resumen

[PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4) es la interfaz de línea de comandos y el entorno de lenguaje de scripts multiplataforma de Microsoft. Diseñado en principio para la administración de sistemas, se ha convertido en una herramienta de propósito general compatible con Windows, macOS y Linux. Este artículo describe cómo integrar x-cmd en PowerShell en Windows.

## Instalar x-cmd

Actualmente, usar x-cmd en `PowerShell` requiere pasar por `Git-Bash`. Asegúrate de tener Git Bash instalado en el sistema y x-cmd correctamente instalado en el entorno de Git Bash.

::::ol
:::li Método 1: Instalación en una línea (recomendado)
Ejecuta el siguiente comando de PowerShell y x-cmd se descargará, instalará y configurará automáticamente:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

Este comando descargará Git Bash y x-cmd cuando sea necesario y ejecutará `x pwsh --setup` para completar la configuración.
:::

:::li Método 2: Configuración manual con Git Bash
Ejecuta en Git Bash:

```bash
x pwsh --setup
```
:::
::::

:::info Importante: directiva de ejecución de PowerShell
La directiva de ejecución predeterminada de PowerShell puede ser Restricted, lo que impide ejecutar cualquier script (incluidos los archivos de configuración) y hace que x-cmd no funcione correctamente.

Usa `Get-ExecutionPolicy -List` para comprobar la directiva de ejecución actual. Se recomienda usar `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` para establecer la directiva y permitir la ejecución de scripts de origen confiable.

Más información en [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4) y [Documentación de Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.4).
:::

## Personalización del tema

Aunque [x-cmd theme](/es/mod/theme.md) solo admite shells POSIX, puedes lograr efectos visuales impresionantes en PowerShell con [Oh My Posh](https://ohmyposh.dev/) y [starship](https://starship.rs):

```bash
x starship
```

```bash
x ohmyposh
```

Los módulos [ohmyposh](/es/mod/ohmyposh.md) y [starship](/es/mod/starship.md) de x-cmd ofrecen vistas previas de temas y comandos de control unificados. Tras la instalación y la activación, el tema se carga automáticamente al iniciar PowerShell, sin configuración adicional.

## Cómo funciona `x pwsh --setup`

`x pwsh --setup` añade lo siguiente al perfil de PowerShell:

```powershell
if (Test-Path "$Home\.x-cmd.root\local\data\pwsh\_index.ps1") { Set-ExecutionPolicy Bypass -Scope Process; . "$Home\.x-cmd.root\local\data\pwsh\_index.ps1" };  # arrancar x-cmd.
```

Este código carga automáticamente el archivo `_index.ps1` cuando arranca PowerShell. Consulta el [código de `x pwsh setup`](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/__setup#L4) y el [código fuente de x-cmd](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/rc/_index.ps1) para más detalles.

:::info
`Set-ExecutionPolicy Bypass -Scope Process` fija el nivel de permisos del proceso actual en `Bypass`, lo que garantiza que los scripts se ejecuten sin problemas.
:::

## FAQ

:::details Recomendación de configuración {open}
Si instalas otras herramientas mediante x-cmd (como fzf o asdf), puede que necesites configuración adicional en el archivo de perfil según los requisitos de esas herramientas. Se recomienda añadir el código de configuración propio **después** del código de arranque de x-cmd.
:::

:::details Uso de comandos @ {open}
Debido al significado especial de `@` en PowerShell, algunos comandos de x-cmd (como `@gpt`, `@gemini`) se han cambiado a `a:gpt`, `a:gemini` en el entorno de PowerShell.
:::

Si tienes cualquier duda, no dudes en [enviar tus comentarios](/es/start/community.md) en el [repositorio de x-cmd](https://github.com/x-cmd/x-cmd).
