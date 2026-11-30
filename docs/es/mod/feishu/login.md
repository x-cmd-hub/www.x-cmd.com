---
url: /es/mod/feishu/login.md
---
# x feishu login

Iniciar sesión para crear un bot de Feishu escaneando un código QR


::: tip Inicio de sesión del bot de Feishu (x feishu login)
Caso de uso: crear un bot inteligente de Feishu escaneando un código QR con la aplicación de Feishu

Este comando obtiene app_id y app_secret y los guarda automáticamente en la configuración

Tras iniciar sesión correctamente, puede usar directamente las funciones del bot inteligente



Detección automática del entorno de ejecución:

  Terminal interactivo - Modo bloqueante, espera el escaneo del QR y guarda la configuración

  No terminal (Agente/canalización) - Modo no bloqueante, devuelve el código QR y la sesión de inmediato



Flujo de trabajo del agente:
  1. x feishu login          - Obtener el código QR
  2. x feishu login --check   - Consultar el estado; guarda la configuración tras un escaneo correcto
:::


## Ejemplos

Escanea el código QR para iniciar sesión y crear el bot de Feishu

```sh
x feishu login
```

Comprobar el estado de inicio de sesión (modo agente)

```sh
x feishu login --check
```

## Uso

```sh
x feishu login
```