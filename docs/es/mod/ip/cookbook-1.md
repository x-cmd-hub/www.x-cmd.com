---
url: /es/mod/ip/cookbook-1.md
---

<Terminal demo="/cookbook/mod/ip.1.en.json" size="large" />

# x ip (1) - Obtén la dirección IP local e información de red

## Obtén las direcciones IP local y pública

Cada sistema operativo usa comandos distintos para obtener la información de la IP local y, en algunos casos, hasta necesitas instalar herramientas adicionales con un gestor de paquetes.

Para simplificar este proceso, `x-cmd` ofrece el comando `x ip`, que te da la misma experiencia en todos los sistemas operativos.

::::ul
::: li Ejecuta `x ip`

```sh
x ip
```

:::
::: li ![x ip](/es/image/mod/ip.1_1.webp)
:::
::::

Tras ejecutarlo, se detectan y se muestran automáticamente tu dirección IP de red local actual y tu dirección IP pública, para que puedas verlas de un vistazo y comprobar el estado de la red.

::: tip
Este comando detecta automáticamente el entorno de red actual, sin configuración manual ni instalar herramientas adicionales.
:::

## Obtén la geolocalización de la IP pública

`x ip` permite obtener la ubicación geográfica de una dirección IP concreta mediante el servicio `ipinfo.io`.

Al ejecutar el siguiente comando se muestran los datos de geolocalización de la IP pública de tu máquina, como el país o la ciudad.

::::ul
::: li Geolocalización de tu IP pública

```sh
x ip geolite
```

:::
::::

Además, puedes consultar la información de ubicación de cualquier otra dirección IP para analizar la distribución geográfica de las conexiones de red.

::::ul
::: li Geolocalización de una IP concreta

```sh
x ip geolite 8.8.8.8
x ip geolite 185.199.108.153
```

:::
::::

::: tip
También puedes usar las IP de servidores DNS públicos habituales para probar el servicio de geolocalización, como las de Google `8.8.8.8` y GitHub `185.199.108.153`.
:::

## Lista los hosts activos de la misma red

`x ip` ofrece una sencilla función de escaneo de IPs que te ayuda a detectar rápido los hosts activos de la misma red local.

Por ejemplo, al ejecutar el siguiente comando se escanean todos los hosts activos de la subred `192.168.89.0/24` y se muestran sus direcciones IP; útil para descubrir dispositivos y diagnosticar problemas de red dentro de la red local.

::::ul
::: li Escanea los hosts activos de la LAN

```sh
x ip map 192.168.89.0/24
```

:::
::: li ![x ip map](/es/image/mod/ip.1_2.webp)
:::
::::

::: tip
La función de escaneo de la red local está pensada para subredes `/24` habituales. Para escanear otras redes, ajusta los parámetros según la configuración real de tu red.
:::

---
[Más] Para saber más sobre el módulo ip, visita el sitio oficial de x-cmd - x-cmd.com/mod/ip
