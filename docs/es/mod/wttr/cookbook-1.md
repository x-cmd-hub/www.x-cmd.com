---
url: /es/mod/wttr/cookbook-1.md
---

# x wttr - Visor de pronósticos meteorológicos

## Inicio rápido

El módulo `x wttr` obtiene la información del pronóstico mediante `wttr.in`. Por defecto detecta automáticamente tu dirección IP y muestra el tiempo de tu ubicación. También puedes indicar una ciudad u otra ubicación con códigos de aeropuerto (códigos IATA), coordenadas GPS o códigos de región.

### Ver el tiempo en la ubicación actual

Solo ejecuta `x wttr` para ver el pronóstico de tu ubicación actual:

```bash
x wttr
```

### Ver el tiempo en una ubicación concreta

Para ver el tiempo de otro lugar, solo añade el nombre de la ubicación después del comando. Por ejemplo, para consultar el tiempo en Zhongshan:

```bash
x wttr zhongshan
```

### Ver la fase lunar

`x wttr` también puede mostrar información sobre la fase lunar. Por defecto enseña la fase actual, o puedes indicar una fecha para ver la fase de ese día concreto:

```bash
x wttr moon  # Ver la fase lunar actual
x wttr moon@2024-03-08 # Ver la fase lunar del 8 de marzo de 2024
```

## Uso avanzado

### Usar el parámetro `--api` para peticiones personalizadas

`wttr.in` ofrece una API con muchos parámetros. Puedes usar el parámetro `--api` para personalizar tu petición. Por ejemplo, para ver el tiempo de hoy:

```bash
x wttr --api ?1
```

### Usar el parámetro `--unit` para fijar las unidades

Con el parámetro `--unit` puedes fijar globalmente las unidades de temperatura y velocidad del viento. Por defecto, `x wttr` elige las unidades adecuadas según la ubicación que pides. Por ejemplo, para usar Celsius y km/h:

```bash
x wttr --unit c,kmh
```

## Más información

`wttr.in` ofrece información meteorológica muy detallada, entre ella:

* Condiciones actuales
* Temperatura
* Humedad
* Velocidad y dirección del viento
* Pronóstico del tiempo para los próximos días (3 por defecto)
* Tiempo por la mañana, al mediodía, por la tarde y de noche

Para más información, visita el [sitio oficial de wttr.in](https://wttr.in) o nuestra página de inicio: [https://x-cmd.com](https://x-cmd.com)
