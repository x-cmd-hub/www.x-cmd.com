---
url: /es/mod/git/sp.md
---
# x git sp

Principalmente para optimizar el acceso a Bitbucket, Codeberg, GitHub y GitLab en China, incluidos los nombres cortos y la configuración de proxies

## Ejemplos

Configurar proxies http, https y socks5 para github, gitlab, codeberg y bitbucket, con la dirección localhost:9999；Este es el escenario más común

```sh
x git sp setup localhost:9999

```

Ver el estado de configuración del proveedor de servicios actual

```sh
x git sp status

```

Borrar el contenido de setup

```sh
x git sp cleanup
```

Configurar los nombres cortos y los proxies mediante HTTP/SSH

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x git sp setup](#x-git-sp-setup) | Inicializar los nombres cortos de proveedores de servicios y configurar el proxy |
| [x git sp cleanup](#x-git-sp-cleanup) | Borrar el contenido de setup |
| [x git sp status](#x-git-sp-status) | Ver el estado de configuración del proveedor de servicios actual |


### x git sp setup

Inicializar los nombres cortos de proveedores de servicios y configurar el proxy


- **Ejemplos**:

Configurar proxies http, https y socks5 para github, gitlab, codeberg y bitbucket, con la dirección localhost:9999；Este es el escenario más común

```sh
x git sp setup localhost:9999

```

Configurar los nombres cortos y los proxies mediante HTTP/SSH

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

- **Uso**:

```sh
x git sp setup [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--http` |  | Configurar el proxy mediante el protocolo http |
| `--ssh` |  | Configurar el proxy mediante el protocolo SSH |
| `--proxy` |  | Configurar el proxy mediante los protocolos http y SSH |


### x git sp cleanup

Borrar el contenido de setup


- **Uso**:

```sh
x git sp cleanup
```

### x git sp status

Ver el estado de configuración del proveedor de servicios actual


- **Uso**:

```sh
x git sp status
```