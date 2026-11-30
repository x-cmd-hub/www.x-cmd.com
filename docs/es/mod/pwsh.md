---
url: /es/mod/pwsh.md
---
# x pwsh

Invocar PowerShell desde terminales WSL2 o Git Bash, ofreciendo capacidades integrales de gestión de Windows que incluyen la gestión de sistemas, procesos y discos

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pwsh --repl](#x-pwsh-repl) | Entrar en el modo de interacción de PowerShell |
| [x pwsh computer](#x-pwsh-computer) | Cambiar el estado del ordenador |
| [x pwsh disk](#x-pwsh-disk) | Administración de discos |
| [x pwsh ip](#x-pwsh-ip) | Administración de direcciones IP |
| [x pwsh log](#x-pwsh-log) | Administración de registros del sistema |
| [x pwsh perf](#x-pwsh-perf) | Administración del rendimiento |
| [x pwsh part](#x-pwsh-part) | Administración de particiones de disco |
| [x pwsh path](#x-pwsh-path) | Administración de rutas del sistema |
| [x pwsh ps](#x-pwsh-ps) | Administración de procesos del sistema |
| [x pwsh service](#x-pwsh-service) | Administración de servicios en segundo plano del sistema |
| [x pwsh kill](#x-pwsh-kill) | Detener uno o más procesos en ejecución |
| [x pwsh lsof](#x-pwsh-lsof) | Obtener la información del ordenador |
| [x pwsh admin](#x-pwsh-admin) | Usar la identidad de administrador |
| [x pwsh setup](#x-pwsh-setup) | Inyectar x-cmd en el entorno de PowerShell, solo se puede usar en el entorno de Git Bash |


### x pwsh --repl

Entrar en el modo de interacción de PowerShell


- **Uso**:

```sh
x pwsh --repl
```

### x pwsh computer

Cambiar el estado del ordenador


- **Uso**:

```sh
x pwsh computer
```

### x pwsh disk

Administración de discos


- **Uso**:

```sh
x pwsh disk
```

### x pwsh ip

Administración de direcciones IP


- **Uso**:

```sh
x pwsh ip [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-c`, `--csv` | Mostrar información de datos de direcciones IP en formato de datos CSV |
| `-j`, `--json` | Mostrar información de datos de direcciones IP en formato de datos JSON |
| `-l`, `--list` | Mostrar información de datos de direcciones IP en formato de lista |


### x pwsh log

Administración de registros del sistema


- **Uso**:

```sh
x pwsh log
```

### x pwsh perf

Administración del rendimiento


- **Uso**:

```sh
x pwsh perf
```

### x pwsh part

Administración de particiones de disco


- **Uso**:

```sh
x pwsh part
```

### x pwsh path

Administración de rutas del sistema


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x pwsh path import](#x-pwsh-path-import) | Importar información de rutas del subsistema WSL2 |
| [x pwsh path ls](#x-pwsh-path-ls) | Listar información de datos de particiones de disco |
| [x pwsh path gitbash](#x-pwsh-path-gitbash) | Obtener la ruta de bash.exe de Git Bash |


### x pwsh path import

Importar información de rutas del subsistema WSL2


- **Uso**:

```sh
x pwsh path import|import2wsl
```

### x pwsh path ls

Listar información de datos de particiones de disco


- **Uso**:

```sh
x pwsh path ls
```

### x pwsh path gitbash

Obtener la ruta de bash.exe de Git Bash


- **Uso**:

```sh
x pwsh path gitbash [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--unix` | Mostrar la ruta en estilo Unix |
| `--windows` | Mostrar la ruta en estilo Windows (predeterminado) |


### x pwsh ps

Administración de procesos del sistema


- **Uso**:

```sh
x pwsh ps
```

### x pwsh service

Administración de servicios en segundo plano del sistema


- **Uso**:

```sh
x pwsh service
```

### x pwsh kill

Detener uno o más procesos en ejecución


- **Uso**:

```sh
x pwsh kill
```

### x pwsh lsof

Obtener la información del ordenador


- **Uso**:

```sh
x pwsh lsof
```

### x pwsh admin

Usar la identidad de administrador


- **Uso**:

```sh
x pwsh admin
```

### x pwsh setup

Inyectar x-cmd en el entorno de PowerShell, solo se puede usar en el entorno de Git Bash


- **Uso**:

```sh
x pwsh setup|--setup
```