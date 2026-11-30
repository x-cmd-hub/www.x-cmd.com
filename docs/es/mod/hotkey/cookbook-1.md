---
url: /es/mod/hotkey/cookbook-1.md
---

# ¿No sabes escribir comandos? Pulsa Ctrl+X y deja que la IA te ayude

¿Te ha pasado esto al escribir comandos en la terminal?

- ¿Los argumentos de un comando son tan complejos que no puedes recordarlos?
- ¿Un error tipográfico llena la pantalla de mensajes y no sabes qué está fallando?
- ¿Has dedicado media hora a buscar en Google y sigues sin estar seguro de cuál es la sintaxis correcta?

**¡Pulsa Ctrl+X y deja que la IA te ayude!** Esta es la función de asistente de IA de la terminal que ofrece x-cmd. Solo pulsa una tecla de acceso rápido, describe lo que necesitas y la IA te da el comando correcto.

## Inicio rápido

```bash
# Configurar el asistente de IA
x hotkey co init

# Vincular el asistente de IA al atajo Ctrl+X
x hotkey use co
```

Una vez activado, **pulsa Ctrl+X cada vez que te topes con un error de comando o no sepas cómo escribir uno**.

## Casos de uso

### Escenario 1: no sabes escribir el comando

Quieres borrar archivos modificados hace tres días, pero no recuerdas los parámetros de `find`. Pulsa **Ctrl+X** para invocar al asistente de IA y escribe tu petición:

```
🤖: Quiero borrar los archivos modificados hace tres días
```

La IA te da enseguida el comando correcto:

```bash
find . -mtime +3 -type f -exec rm {} \;
```

### Escenario 2: no entiendes los mensajes de error

Ejecutas un comando de `docker` y te llegan páginas de errores en inglés, que te desbordan:

```
$ docker run nginx
docker: Error response from daemon: driver failed programming external connectivity on endpoint web:
Error starting userland proxy: listen tcp4 0.0.0.0:80: bind: address already in use.
```

Pulsa **Ctrl+X** para invocar a la IA y pega el mensaje de error:

```
🤖: ¿Qué significa este error? ¿Cómo lo soluciono?
```

La IA analiza la causa al momento y propone una solución:

```
El puerto 80 está ocupado. Detén el proceso que lo usa o utiliza otro puerto:
docker run -p 8080:80 nginx
```

**¡Se acabó copiar mensajes de error para buscarlos en Google!**

### Escenario 3: comandos multiplataforma

En el trabajo usas macOS y en casa un servidor Linux: algunos parámetros de comando cambian:

```
$ tar -I pigz -cf archive.tar.gz folder/
tar: unrecognized option '-I'
```

Pulsa **Ctrl+X** para invocar a la IA y describe tu problema:

```
🤖: ¿Por qué este comando no funciona en macOS?
```

La IA sabe que estás en macOS y te da una alternativa compatible:

```
macOS no tiene pigz. Usa el gzip que viene de serie en su lugar:
tar -czvf archive.tar.gz folder/
```

## Frente a la búsqueda en el navegador

| Escenario | Búsqueda en el navegador | Pulsar Ctrl+X |
|-----------|--------------------------|----------------|
| Consultar la sintaxis de un comando | Buscar "linux borrar archivos modificados hace 3 días", recorrer n resultados y comparar cuál es el correcto | Describes lo que necesitas y la IA te da la respuesta directamente |
| Resolver errores | Copiar el error → pegarlo en el buscador → encontrar un blog → comparar soluciones | Pegar el error a la IA → solución al instante |
| Consultar el uso de un parámetro | Buscar "parámetros del comando tar" → leer páginas man largas | Preguntar a la IA → una explicación sencilla |

**Ganancia de eficiencia:**

- No tienes que cambiar de ventana (navegador ↔ terminal)
- Sin anuncios ni spam que tengas que ir saltando
- La IA conoce tu sistema, así que las respuestas son más precisas

## Preguntas frecuentes

### Q: Pulso Ctrl+X y no pasa nada

- Primero ejecuta `x hotkey use co` para activar la función
- Bash 3.x requiere pulsar Ctrl+X dos veces; Bash 4.x/Zsh solo una
- Asegúrate de estar usando Bash o Zsh

### Q: ¿Necesito configurar una API key?

Sí. En el primer uso te guiará para configurar la API key de un proveedor de IA (OpenAI, Claude, etc.).

### Q: ¿Qué proveedores de IA admite?

Admite los principales servicios de IA: OpenAI, Claude, DeepSeek, Gemini, Tongyi Qianwen y más.
