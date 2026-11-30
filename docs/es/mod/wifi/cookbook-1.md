---
url: /es/mod/wifi/cookbook-1.md
---

# No solo ver la información del WiFi — escanea, conecta y gestiona las redes guardadas

Los comandos de WiFi en macOS son largos y difíciles de recordar: `networksetup` necesita una larga cadena de parámetros solo para escanear, y `airport` exige que primero averigües su ruta. ¿Estás trabajando sobre el terreno o ayudando a alguien a diagnosticar problemas de red? De estos comandos no te acordarás nunca.

`x wifi` no se limita a mostrar información: escanea, conecta y gestiona las redes guardadas. La intensidad de la señal va codificada por colores, así no tienes que adivinar cuál es más fuerte.

## Inicio rápido

```bash
x wifi                        # información del adaptador + redes disponibles
```

![x wifi](/es/image/mod/wifi.1_1.webp)

Los subcomandos están organizados por finalidad:

- **`x wifi`**: información del adaptador + redes disponibles, una vista rápida del entorno WiFi actual
- **`x wifi scan`**: recorre los AP cercanos, con la intensidad de la señal codificada por colores
- **`x wifi connect SSID password`**: se conecta directamente al WiFi
- **`x wifi prefer ls`**: lista todas las redes guardadas

## FAQ

### ¿Por qué muchos SSID aparecen como `<redacted>` en los resultados del escaneo?

Es una restricción de privacidad de macOS. Desde macOS 10.15, las apps sin los Servicios de Ubicación activados no pueden acceder a los SSID de WiFi. Solución: ve a Ajustes del Sistema → Privacidad y seguridad → Servicios de Ubicación y activa los Servicios de Ubicación para tu app de terminal (Terminal, iTerm2, etc.).

### ¿Cuál es la diferencia entre stat y scan?

- **`x wifi stat`**: muestra todas las redes disponibles (conexión actual + escaneadas), con la conexión actual marcada con `*` en la columna CUR, además de información del tipo de adaptador y su estado
- **`x wifi scan`**: solo escanea las redes cercanas, con una columna SAVED adicional que marca las redes conocidas o preferidas
- En resumen: stat se centra en "a qué estoy conectado" y scan en "qué hay a mi alrededor"

### ¿Cómo me conecto a una red empresarial (EAP / 802.1X)?

`x wifi connect` solo admite por ahora WPA/WPA2 Personal (autenticación estándar por contraseña). No es compatible con la autenticación empresarial EAP/802.1X (como PEAP, EAP-TLS, EAP-TTLS, etc.).
