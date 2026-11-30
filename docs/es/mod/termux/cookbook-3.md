---
url: /es/mod/termux/cookbook-3.md
---

# Usar Termux API con eficiencia

[Termux:API](https://github.com/termux/termux-api) ofrece a Termux una interfaz para acceder a las funcionalidades del sistema Android, de modo que puedes controlar desde la línea de comandos algunas capacidades del hardware del dispositivo, como la información de la batería, la vibración, los SMS y la síntesis de voz (TTS). Sin embargo, los comandos nativos están bastante repartidos, lo que supone una barrera de entrada para quien empieza.

`x-cmd` encapsula estas funcionalidades y las unifica en el conjunto de comandos `m`. Así, las operaciones relacionadas son más fáciles de invocar y de recordar, lo que mejora mucho la usabilidad, especialmente para los usuarios nuevos.

## Casos de uso

### 📊 `m info`: obtener información del entorno de Termux

Este comando muestra datos detallados: versión de Android, arquitectura de la CPU, permisos de la aplicación y versiones de los paquetes, todo de un vistazo. Es ideal para diagnosticar, depurar y dar feedback.
```bash
m info
```
![info](/es/image/mod/termux_info.webp)

### 2. 🎙️ `m say`: hacer que el terminal hable

Este comando invoca el motor de voz del sistema para leer en voz alta el contenido que le indiques (requiere que el dispositivo admita TTS).
```bash
m say "Hello, Termux user"
```
> Sirve para recordatorios por voz, asistentes que responden con sonido o incluso scripts de automatización que "hablan". Mientras el sistema pueda sintetizar voz (la mayoría de dispositivos Android ya la traen de serie), puede hablar.

### 💬 `m sms`: control de SMS desde el terminal

Sin necesidad de una app de terceros, puedes leer y enviar mensajes SMS directamente desde la línea de comandos:

```bash
m sms ls                    # Leer los SMS recientes
m sms send -n <phone> "Hello"   # Enviar un mensaje SMS
```

Por defecto lee los 100 SMS más recientes y los presenta con una estructura clara y una salida limpia. Va bien para escenarios como copias de seguridad automáticas, monitorización de contenido y automatización de pruebas.
![sms](/es/image/mod/termux_sms.webp)

---

### 🔋 `m battery`: gestionar el estado de la batería

Consulta el estado de la batería en tiempo real: `x-cmd` muestra el porcentaje actual, el estado de carga, la salud de la batería, el voltaje y otros datos con un formato estructurado.

```bash
m battery
```

Te sirve para monitorización remota, detección de batería baja y para disparar scripts. Por ejemplo, puedes escribir un script que envíe una notificación o ejecute un comando automáticamente cuando el nivel de batería baje del 15%.
![battery](/es/image/mod/termux_battery.webp)

---

### 🌐 `m open` / `m br`: abrir páginas web y archivos desde el terminal

Para abrir archivos locales o enlaces en línea:
```bash
m open https://x-cmd.com
m open ./mydoc.pdf
```

Para navegar por la web de forma directa:
```bash
m br baidu.com
```

### 📳 `m vibrate`: controlar la vibración del teléfono

Este comando hace vibrar el teléfono durante el tiempo que indiques (en milisegundos), con 200ms por defecto.
```bash
m vibrate              # Vibra 200ms por defecto
m vibrate 1000         # Vibra durante 1 segundo
m vibrate -f 3000      # Fuerza la vibración durante 3 segundos (incluso en silencio)
```

## Cómo instalar Termux:API

Proceso de instalación óptimo:

1. **Primero, instala la aplicación Termux:API.** (La recomendación oficial de Termux es descargarla desde la tienda de aplicaciones F-Droid o desde las [releases del plugin Termux:API](https://github.com/termux/termux-api/releases).)
2. **Después, instala la aplicación principal de Termux.** (La recomendación oficial de Termux es descargarla desde la tienda de aplicaciones F-Droid o desde las [releases de la app principal de Termux](https://github.com/termux/termux-app/releases).)
3. Lanza **Termux:API** y luego **Termux App**, en ese orden exacto.
4. Dentro del terminal de Termux, instala `termux-api` con `termux pkg`:
```bash
pkg update
pkg install termux-api
```

**Notas importantes:**
1. **Gestión de permisos**
   La aplicación de Termux solicitará los permisos que necesite según sus funcionalidades. Concédelos cuando sea necesario.
2. **Requisitos para el funcionamiento en segundo plano**
   - Tanto **Termux:API** como la aplicación principal **Termux** deben seguir ejecutándose en segundo plano al mismo tiempo.
   - **Explicación del mecanismo**:
     - La aplicación principal de Termux (cliente) se comunica con Termux:API (servidor) mediante el toolkit `termux-api`.
     - Termux:API actúa como servidor y aporta soporte de funciones a nivel de sistema.
   - **Requisito fundamental**: cuando uses las funcionalidades de `termux-api`, es indispensable que la aplicación Termux:API siga activa.
> 📌 **Consejo**: algunos sistemas Android imponen restricciones a los servicios en segundo plano.

## Conclusión: invocar con más eficiencia las funcionalidades de Termux y Android

Termux ya trae interfaces para acceder a las capacidades del sistema Android, aunque su uso queda algo disperso. Con el envoltorio de comandos `m` que ofrece `x-cmd`, puedes invocar rápido funcionalidades como la voz, los SMS, el estado de la batería o la vibración sin memorizar comandos complejos.

Esta herramienta encaja bien con desarrolladores o usuarios de terminal que quieran aprovechar Termux para scripts de automatización, monitorización del sistema, notificaciones de datos y escenarios similares, mejorando de forma notable la usabilidad práctica y la eficiencia operativa.
