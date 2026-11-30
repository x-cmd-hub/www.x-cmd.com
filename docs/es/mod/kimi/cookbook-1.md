---
url: /es/mod/kimi/cookbook-1.md
---

# Más rápido que Claude Code: el asistente de programación con IA de origen chino Kimi Code

¿Usas Claude Code o Cursor con conexiones inestables y timeouts constantes?

Hoy te traigo una opción mejor: accesible directamente en China, con mejor comprensión del chino y un manejo del terminal muy superior — **Kimi CLI**.

## ¿Qué es Kimi CLI?

Kimi CLI es un agente de programación con IA para terminal lanzado por Moonshot AI.

| Característica | Claude Code | Cursor | Kimi CLI |
|----------------|-------------|--------|----------|
| Red | Requiere VPN | Requiere VPN | **Accesible en China** |
| Chino | Normal | Normal | **Más fuerte** |
| Terminal | Limitado | Ninguno | **Control total** |

## Instalación

Un comando:

```sh
x kimi
```

Se instala solo en la primera ejecución. Para actualizar:

```sh
x kimi --upgrade
```

## Ventajas principales

### 1. Accesible en China, sin VPN

Claude Code y Cursor necesitan ambos una conexión VPN estable. Kimi CLI funciona directamente en China, con respuestas más rápidas y estables.

### 2. Mejor comprensión del chino

Como IA de origen chino, Kimi entiende las instrucciones en chino con más precisión:

```
帮我写一个批量重命名图片的脚本，按拍摄日期重命名
```

El ejemplo está redactado en chino a propósito. Kimi entiende contextos como "fecha de captura" mejor que Claude.

### 3. Terminal nativo de verdad

Pulsa `Ctrl-X` para cambiar al modo de comandos de shell y la IA ejecuta cualquier comando del terminal por ti:

```
帮我创建一个 React 项目并启动开发服务器
```

También este ejemplo está redactado en chino a propósito. Kimi ejecutará `npx create-react-app`, `npm install`, `npm start` uno detrás de otro, todo de una sola vez.

### 4. Soporte del protocolo ACP

Soporte nativo del Agent Client Protocol, integrado sin fricción en Zed, JetBrains y otros editores:

```json
{
  "agent_servers": {
    "Kimi Code CLI": {
      "command": "kimi",
      "args": ["acp"],
      "env": {}
    }
  }
}
```

## Comparación en la práctica

### Escenario: corregir errores

**Cursor**: abrir el editor → esperar la indexación → clic derecho en AI Chat → pegar el error → 30s+

**Kimi CLI**: "Mira este error: TypeError: Cannot read property 'map' of undefined", resultado en 3 segundos.

### Escenario: escribir scripts

Kimi entiende mejor las instrucciones en chino y es capaz de cumplir requisitos complejos.

## Cuándo usar Kimi CLI

- Conexiones inestables, respuestas lentas
- Muchas instrucciones en chino
- Escenarios puramente de terminal
- Quieres una respuesta más rápida

## Resumen

- Instalación: `x kimi`
- Actualización: `x kimi --upgrade`
- Sitio web: https://github.com/MoonshotAI/kimi-cli

¿Te ha resultado útil? Dale like y compártelo～
