---
url: /es/mod/tping/cookbook-2.md
---

# ¿El servidor en la nube no responde al ping? La culpa es del «alzamiento de las cámaras» de 2016

Levantas un servidor en la nube, el SSH funciona, Nginx está sirviendo tráfico felizmente y, por costumbre, disparas un ping: nada. Primer instinto: ¿está roto el servidor? Abres un ticket, revisas el grupo de seguridad, tocas el firewall y, después de dar vueltas por todo el stack, por fin caes en: **los proveedores de nube bloquean ICMP por defecto. Tu ping nunca iba a pasar.**

En la política de seguridad por defecto de casi todos los proveedores de nube, el ICMP entrante está desactivado. Y la razón se remonta a un único desastre de internet desatado por cámaras web.

## El día en que las cámaras tumbaron internet

En octubre de 2016, Dyn —un importante proveedor de DNS de EE. UU.— recibió un ataque DDoS récord que dejó fuera de servicio a Twitter, GitHub, Reddit, Netflix y una larga lista de otros. La fuente del ataque no era una botnet de servidores. Eran decenas de millones de cámaras conectadas a internet, repartidas por todo el globo, infectadas por un malware llamado Mirai, que colectivamente se «amotinaron» y lanzaron una marea de tráfico ICMP y UDP contra Dyn, ahogando por completo el servicio de DNS.

Tras el incidente, AWS, Alibaba Cloud y Tencent Cloud tomaron la misma decisión: **hornear «bloquear el ICMP entrante» en la política de seguridad por defecto.**

## Que llegue el ICMP no significa que llegue el servicio

`ping` viaja sobre ICMP. Cuando el proveedor de nube bloquea el ICMP entrante, cada ping se descarta, no porque tu servidor esté caído, sino porque el propio protocolo de sondeo fue interceptado.

Pero aunque el ICMP no estuviera bloqueado, `ping` no es una forma fiable de sondear un servidor de servicio en primer lugar. El ICMP tiene la prioridad más baja en la pila de red: los routers lo tiran primero cuando están congestionados. En otras palabras, que un ping falle no significa que tu servicio esté caído, y que un ping funcione solo demuestra que la capa de red es alcanzable. Sobre la capa de servicio no dice absolutamente nada.

Solo hay un criterio fiable: **¿se puede establecer realmente una conexión TCP?** Prueba un handshake contra 22 (SSH), 80 (HTTP), 443 (HTTPS) y 3306 (MySQL). Solo cuando esos handshakes se completan limpiamente puedes estar seguro de que el puerto está escuchando y el servicio responde.

Eso es exactamente lo que hace `x tping`. Usa TCP para hacer handshake con el puerto de destino y mide la latencia de ese handshake contra el puerto real del servicio: sin instalar nmap y sin necesidad de Wireshark.

## Leer el estado real del servidor por TCP

* **Comprobación de vida de un servidor nuevo**: acabas de comprar una instancia en la nube, el SSH funciona pero el ping no, y eso te inquieta. Ejecuta `x tping --bar my-server.com:22` y el gráfico de barras te muestra la latencia del handshake del puerto SSH en tiempo real. Si ves pulsar las barras verdes, ya lo sabes: *la máquina está viva; solo han bloqueado el ICMP.*
* **Comparación de latencia entre varios nodos**: tu servicio corre en Tokio y Fráncfort. ¿Cuál está más cerca? Ejecuta `x tping --bar node-tokyo.com:443` frente a `x tping --bar node-frankfurt.com:443`, alinea los gráficos de barras y el nodo más rápido salta a la vista.
* **Observación de la estabilidad a largo plazo**: sospechas que un puerto se queda en timeout de forma intermitente y quieres capturar la distribución de latencia durante un intervalo. Ejecuta `x tping --heatmap my-server.com:443`: el mapa de calor deja al descubierto la fluctuación de la latencia y muestra exactamente qué segundos temblaron y durante cuánto.

---
Que los proveedores de nube bloqueen el ICMP es un hecho consumado, pero eso no te quita la capacidad de sondear la red. La próxima vez que el ping falle, no saltes directamente a «el servidor está muerto»: prueba `x tping <host>:<port>` y palpa el puerto real del servicio por TCP.
