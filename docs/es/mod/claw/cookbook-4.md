---
url: /es/mod/claw/cookbook-4.md
---

# Conectar WeChat Work con el agente de IA

`x qywx` da acceso a los bots de WeChat Work. Con `x claw` puedes interactuar con los agentes de IA directamente desde WeChat Work.

## Crear un bot de WeChat Work

1. En el cliente WxWork, haz clic en "Workbench" - "Robot inteligente", luego "Crear robot" - "Creación manual", y elige el modo API para crearlo

![Crear robot](/es/image/mod/openclaw.8_1.webp)
![Elegir el modo API para crear](/es/image/mod/openclaw.8_2.webp)

2. Elige crearlo en modo "Conexión larga", obtén el **Bot ID** y el **Secret**, y guárdalos para usarlos más tarde

![Elegir conexión larga y obtener las credenciales](/es/image/mod/openclaw.8_3.webp)

## Configuración inicial

Configura las credenciales:

```bash
x qywx init
```

## Arrancar el servicio

```bash
x qywx abot service start
```

El servicio se ejecuta en segundo plano.

## Arrancar Claw

```bash
x claw start
```

## Empezar a usarlo

Envía un mensaje al bot en WeChat Work. `x claw` lo recibe, lo procesa y responde automáticamente a través de Claude Code.
