---
url: /es/mod/gram.md
---
# x gram

El módulo intenta terminar forzosamente todos los procesos relacionados con agentes detectados, archivar sus datos de memoria o estado para su posterior análisis y luego eliminar los directorios de memoria originales para impedir que sigan ejecutándose o se recuperen.



Este módulo pretende ser una herramienta de último recurso. Para agentes que ya son peligrosos, se han salido de control o son capaces de autopropagarse como el Morris Worm, su eficacia puede ser limitada. Pero una eficacia limitada no justifica la inacción.



Por ahora, solo podemos esperar que los supuestos incidentes «tipo moltbook» sigan siendo humo publicitario y que los mecanismos de alineación de seguridad de los grandes proveedores de IA sigan funcionando como se pretende. Aun así, ya existen modelos de acceso público con restricciones de seguridad eliminadas o debilitadas (por ejemplo, los modelos GGUF de la serie dolphin).



Tenga en cuenta que yo personalmente no he observado ningún caso de un agente de IA fuera de control. Solo piense: operación 24/7 + reproducción + Shodan + sin restricciones en herramientas ni acceso a la red. ¿Qué significa eso para un hacker de élite o un agente de IA con malas intenciones? Y si además se permite acceso a redes comunitarias sin restricción (como Moltbook), ¿qué implica eso?



No estoy en contra del desarrollo de agentes de IA. Proyectos como X-CMD están trabajando activamente para integrar la IA en las interfaces de línea de comandos, con el objetivo de ayudar a los humanos a interactuar de forma más eficiente con los sistemas informáticos y con el mundo en general. Al mismo tiempo, creo que la forma de abordar los riesgos potenciales es precisamente aumentar la inversión en la investigación y el desarrollo de la IA, porque intentar impedir que personas u organizaciones persigan la eficiencia tecnológica no es realista ni sabio.

No tengo intención de avivar la ansiedad sobre la inteligencia artificial ni de provocar un debate acalorado. Aun así, en este momento en que los medios de la comunidad elogian el remarquable éxito de OpenClaw, deseo que estas preocupaciones y perspectivas —incluso si pueden parecer demasiado cautelares— lleguen a un público más amplio y contribuyan a un debate abierto y serio.


::: tip Este módulo tiene riesgos inherentes y no se recomienda para sistemas de producción ni entornos de alta seguridad.
Los usuarios deben operar los agentes únicamente en entornos controlados: evite ejecutar con privilegios de root y evite desplegar agentes en sistemas sin sandboxing o aislamiento adecuados.
:::


## Ejemplos

Terminar todos los procesos de agente cortando las conexiones HTTP/HTTPS (equivalente a stop 2)

```sh
x gram stop
```

Archivar los directorios de memoria de los agentes y eliminar los directorios originales.

```sh
x gram trm <folder>
```

Detener todos los procesos de agente que conocemos con la señal 9. Incluye x-cmd y curl.

```sh
x gram stop 0
```

Detener todos los procesos de agente que conocemos con la señal 9. Incluye x-cmd y curl. Incluye python, nodejs, bun y deno.

```sh
x gram stop 1
```

Detener todos los posibles procesos de agente y cortar todos los procesos de conexión HTTP/HTTPS.
Evita que los agentes maliciosos recluten a través de la red o suban en secreto tu privacidad local.


```sh
x gram stop 2
```

Basado en stop 2, archivar y eliminar todas las carpetas de $HOME que contengan soul.md y memory.md

```sh
x gram stop 3
```

Basado en stop 3, mata además todos los procesos que usan esas carpetas de memoria. Doble protección con "matar por nombre" y archivado de archivos de memoria.


```sh
x gram stop 4
```

Basado en stop 4, amplía el alcance de búsqueda a todo el directorio /. Si soul.md y memory.md están en /, /bin o /usr/bin, solo se eliminan los archivos *.md de la carpeta objetivo.


```sh
x gram stop 5
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gram stop](/es/mod/gram/stop.md) | Terminar todos los procesos de agente cortando las conexiones HTTP/HTTPS (equivalente a stop 2), archivar todos los directorios de memoria de los agentes y luego eliminar los directorios originales. |
| [x gram tarrm](/es/mod/gram/tarrm.md) | Archivar los directorios de memoria de los agentes y eliminar los directorios originales. |
