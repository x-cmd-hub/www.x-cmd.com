---
url: /es/mod/speckit.md
---
# x speckit

Un módulo de extensiones para Spec Kit, diseñado para ayudar a los usuarios a instalar y utilizar rápidamente su componente principal, la CLI Specify (comando: specify).

Spec Kit es una herramienta de desarrollo dirigido por especificaciones que guía a los desarrolladores y a las herramientas de IA para estandarizar el flujo de trabajo "requisito → plan → tarea → implementación".

Esta metodología busca eliminar la incertidumbre de la programación por "intuición", garantizando que cada paso del proceso de desarrollo esté estrechamente alineado con los objetivos iniciales, lo que permite obtener resultados altamente predecibles y de alta calidad.

## Ejemplos

Inicializar en el directorio actual (selección interactiva de IA)

```sh
x speckit init
```

Inicializar con el asistente Claude

```sh
x speckit init my-project --ai claude
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x speckit init](/es/mod/speckit/init.md) | Inicializar un nuevo proyecto Specify desde la plantilla más reciente (equivalente a `x speckit specify init`) |
| [x speckit check](/es/mod/speckit/check.md) | Comprobar que todas las herramientas necesarias están instaladas |
| [x speckit specify](/es/mod/speckit/specify.md) | Usar el comando specify |
