---
url: /es/mod/advise/autoload.md
---
# x advise autoload

Gestionar el modo de carga automática de la finalización de comandos de x-cmd


::: tip auto: Carga automática (por defecto). Antes de cargar x-cmd/advise y bash/zsh-completion, comprueba si bash/zsh-completion y carapace ya están cargados para evitar que las finalizaciones de x-cmd los sobrescriban.
all: Carga todas las finalizaciones, incluidos los comandos de x-cmd, así como x-cmd/advise y bash/zsh-completion.

x: Carga solo las finalizaciones de comandos de x-cmd, sin cargar x-cmd/advise ni bash/zsh-completion.

never: Deshabilita todas las funcionalidades de finalización de comandos de x-cmd.
:::


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x advise autoload get](#x-advise-autoload-get) | Obtener el modo de carga automática actual (por defecto auto) |
| [x advise autoload set](#x-advise-autoload-set) | Establecer el modo de carga automática actual |


### x advise autoload get

Obtener el modo de carga automática actual (por defecto auto)


- **Uso**:

```sh
x advise autoload get
```

### x advise autoload set

Establecer el modo de carga automática actual


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x advise autoload set auto](#x-advise-autoload-set-auto) | Carga automática (por defecto). Antes de cargar x-cmd/advise y bash/zsh-completion, comprueba si bash/zsh-completion y carapace ya están cargados para evitar que las finalizaciones de x-cmd los sobrescriban |
| [x advise autoload set all](#x-advise-autoload-set-all) | Carga todas las finalizaciones, incluidos los comandos de x-cmd, así como x-cmd/advise y bash/zsh-completion |
| [x advise autoload set x](#x-advise-autoload-set-x) | Carga solo las finalizaciones de comandos de x-cmd, sin cargar x-cmd/advise ni bash/zsh-completion |
| [x advise autoload set never](#x-advise-autoload-set-never) | Deshabilita todas las funcionalidades de finalización de comandos de x-cmd |


### x advise autoload set auto

Carga automática (por defecto). Antes de cargar x-cmd/advise y bash/zsh-completion, comprueba si bash/zsh-completion y carapace ya están cargados para evitar que las finalizaciones de x-cmd los sobrescriban


- **Uso**:

```sh
x advise autoload set auto
```

### x advise autoload set all

Carga todas las finalizaciones, incluidos los comandos de x-cmd, así como x-cmd/advise y bash/zsh-completion


- **Uso**:

```sh
x advise autoload set all
```

### x advise autoload set x

Carga solo las finalizaciones de comandos de x-cmd, sin cargar x-cmd/advise ni bash/zsh-completion


- **Uso**:

```sh
x advise autoload set x
```

### x advise autoload set never

Deshabilita todas las funcionalidades de finalización de comandos de x-cmd


- **Uso**:

```sh
x advise autoload set never
```