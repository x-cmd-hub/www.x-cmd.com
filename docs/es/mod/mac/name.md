---
url: /es/mod/mac/name.md
---
# x mac name

Gestionar los nombres de los dispositivos

## Ejemplos

Obtener la información actual del nombre del dispositivo macOS

```sh
x mac name get
```

Establecer el nombre del dispositivo en "MyMac"

```sh
x mac name set MyMac
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac name get](#x-mac-name-get) | Obtener la información actual del nombre de host, incluido el nombre del equipo, del host y del host local |
| [x mac name set](#x-mac-name-set) | Establecer el nombre del dispositivo macOS, aplicado al nombre del equipo, del host, del host local y al nombre NetBIOS |


### x mac name get

Obtener la información actual del nombre de host, incluido el nombre del equipo, del host y del host local


- **Uso**:

```sh
x mac name get
```

### x mac name set

Establecer el nombre del dispositivo macOS, aplicado al nombre del equipo, del host, del host local y al nombre NetBIOS


- **Uso**:

```sh
x mac name set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nuevo nombre que se va a establecer |
