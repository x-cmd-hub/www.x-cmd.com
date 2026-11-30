---
url: /es/mod/openclaw.md
---
# x openclaw

OpenClaw es un asistente personal de IA que se ejecuta localmente en tu propio dispositivo.

Este módulo proporciona la inicialización del entorno con un solo clic, con detección e instalación automáticas de OpenClaw y sus dependencias más recientes.

Proyecto: https://github.com/openclaw/openclaw

## Ejemplos

Instalar OpenClaw y todas las dependencias necesarias para la última versión.

```sh
x openclaw --install
```

Configurar OpenClaw para integrarlo con WXwork

```sh
x openclaw --setup qywx
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x openclaw --install](/es/mod/openclaw/--install.md) | Instalar OpenClaw y sus dependencias de entorno más recientes. |
| [x openclaw --uninstall](/es/mod/openclaw/--uninstall.md) | Desinstalar OpenClaw, incluidos los binarios, el servicio de gateway, los archivos de configuración y el espacio de trabajo. |
| [x openclaw --setup](/es/mod/openclaw/--setup.md) | Configurar rápidamente los modelos, el software de chat, etc. de OpenClaw. |
| [x openclaw service](/es/mod/openclaw/service.md) | Administrar el servicio de gateway |
