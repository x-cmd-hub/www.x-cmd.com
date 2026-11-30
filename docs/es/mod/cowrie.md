---
url: /es/mod/cowrie.md
---
# x cowrie

El módulo cowrie, basado en Docker, ofrece una forma sencilla de iniciar y gestionar cowrie, lo que facilita a los usuarios configurar y probar sus propios entornos de honeypot.

Cowrie (https://github.com/cowrie/cowrie) es un proyecto de honeypot interactivo de código abierto. Simula un entorno real de servicios SSH y Telnet, permitiendo que los atacantes se muevan libremente dentro del honeypot, registrando todas sus acciones para un análisis posterior de sus patrones de ataque y la recopilación de código malicioso.

## Ejemplos

Crear y ejecutar un contenedor de cowrie usando la configuración predeterminada

```sh
x cowrie run
```

Crear e iniciar un contenedor de Cowrie llamado 'test'

```sh
x cowrie run --name test
```

Conectarse al contenedor de cowrie que se ejecuta en el puerto 2223 mediante ssh

```sh
x cowrie test
```

Mostrar los registros en ejecución del contenedor de cowrie

```sh
x cowrie log
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cowrie run](/es/mod/cowrie/run.md) | Crear y ejecutar el contenedor de cowrie |
| [x cowrie test](/es/mod/cowrie/test.md) | Conectarse al contenedor de Cowrie en ejecución mediante ssh |
| [x cowrie log](/es/mod/cowrie/log.md) | Mostrar los registros del contenedor de cowrie |
| [x cowrie status](/es/mod/cowrie/status.md) | Mostrar el estado del contenedor de cowrie |
| [x cowrie stop](/es/mod/cowrie/stop.md) | Detener el contenedor de cowrie |
| [x cowrie restart](/es/mod/cowrie/restart.md) | Reiniciar el contenedor de cowrie |
