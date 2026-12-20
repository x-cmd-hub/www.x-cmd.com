---
url: /es/mod/wifi.md
---
# x wifi

Herramienta WiFi: varios modos (x wifi, x wifi info, x wifi stat, x wifi scan, x wifi connect, ...), multiplataforma, color TTY


::: tip Herramienta WiFi con varios modos:
- "x wifi" (predeterminado = sum): información del hardware de la interfaz + tabla de todas las redes disponibles
- "x wifi info": información del hardware del adaptador WiFi (tipo de tarjeta, MAC, firmware, modos PHY)
- "x wifi stat": tabla compacta de todas las redes disponibles (actual + exploradas),

  la red actual marcada con *, como "x disk stat"
- "x wifi scan": explorar redes cercanas con la columna SAVED que muestra las redes conocidas
- "x wifi connect": conectar a una red WiFi
- "x wifi enable/disable": activar/desactivar WiFi
- "x wifi prefer": gestionar redes guardadas/preferidas

Multiplataforma (macOS/Linux/Windows) con soporte de color TTY.
:::


## Ejemplos

Ejemplo: Mostrar descripción general completa de WiFi (info + tabla de redes)

```sh
x wifi
```

Ejemplo: Forzar actualización de caché, volver a obtener información de WiFi

```sh
x wifi info --fresh
```

Ejemplo: Mostrar tabla de todas las redes disponibles

```sh
x wifi stat
```

Ejemplo: Explorar redes WiFi cercanas

```sh
x wifi scan
```

Ejemplo: Conectar a una red protegida

```sh
x wifi connect MyNetwork mypassword
```

Ejemplo: Listar redes guardadas

```sh
x wifi prefer ls
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x wifi sum](/es/mod/wifi/sum.md) | Mostrar descripción general completa de WiFi (igual que ejecutar "x wifi" sin argumentos). |
| [x wifi info](/es/mod/wifi/info.md) | Información del hardware del adaptador WiFi. Use --simple para mostrar solo interfaz/tarjeta/MAC/estado. |
| [x wifi stat](/es/mod/wifi/stat.md) | Tabla compacta de todas las redes disponibles. Señal con colores: verde/cian/amarillo/rojo. |
| [x wifi scan](/es/mod/wifi/scan.md) | Explorar redes cercanas. Muestra SSID, PHY, canal, seguridad, SAVED (*=conocida), señal. |
| [x wifi connect](/es/mod/wifi/connect.md) | Conectar a WiFi por SSID. Proporcione la contraseña para redes protegidas. |
| [x wifi enable](/es/mod/wifi/enable.md) | Activar WiFi. |
| [x wifi disable](/es/mod/wifi/disable.md) | Desactivar WiFi. |
| [x wifi prefer](/es/mod/wifi/prefer.md) | Gestionar redes guardadas. ls: listar, forget &lt;SSID&gt;: eliminar. |
