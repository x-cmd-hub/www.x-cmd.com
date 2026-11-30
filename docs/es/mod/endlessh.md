---
url: /es/mod/endlessh.md
---
# x endlessh

El módulo endlessh es un módulo wrapper basado en Docker que ofrece capacidades de inicio rápido y gestión para endlessh-go.

endlessh-go (https://github.com/shizunge/endlessh-go) es una herramienta honeypot implementada en Go. Hereda las potentes características de endlessh, como retrasar las respuestas para dejar en estado suspendido a los escáneres maliciosos o scripts de ataque automatizados, consumiendo así el tiempo y los recursos del atacante.

A diferencia de endlessh, puede exportar métricas de Prometheus y paneles de Grafana, ofreciendo a los usuarios una visualización más intuitiva de las fuentes de ataque (quienes necesiten usar el panel visual pueden encontrar instrucciones detalladas en el repositorio Github de endlessh-go).

## Ejemplos

Crear y ejecutar un contenedor endlessh usando la configuración predeterminada

```sh
x endlessh run
```

Crear e iniciar un contenedor endlessh llamado 'test'

```sh
x endlessh run --name test
```

Conectarse mediante ssh al contenedor endlessh que se ejecuta en el puerto 2222

```sh
x endlessh test
```

Mostrar los registros en ejecución del contenedor endlessh

```sh
x endlessh log
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x endlessh run](/es/mod/endlessh/run.md) | Crear y ejecutar el contenedor endlessh |
| [x endlessh test](/es/mod/endlessh/test.md) | Conectarse mediante ssh al contenedor endlessh en ejecución |
| [x endlessh log](/es/mod/endlessh/log.md) | Mostrar los registros en ejecución del contenedor endlessh |
| [x endlessh status](/es/mod/endlessh/status.md) | Mostrar el estado del contenedor endlessh |
| [x endlessh stop](/es/mod/endlessh/stop.md) | Detener el contenedor endlessh |
| [x endlessh restart](/es/mod/endlessh/restart.md) | Reiniciar el contenedor endlessh |
