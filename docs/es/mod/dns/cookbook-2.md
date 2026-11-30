---
url: /es/mod/dns/cookbook-2.md
---

# ¿Páginas lentas? Usa esa "IP rechazada" como tu DNS y mira cómo vuela el primer renderizado

Haces clic en un enlace, el navegador da vueltas durante tres segundos, más dos segundos de pantalla en blanco, y el contenido va apareciendo poco a poco. Mi primer pensamiento fue que el Wi-Fi estaba fallando, así que reinicié el router. El segundo fue que mi plan de fibra no daba más, y casi me planteo subirlo. Entonces ejecuté un comando rápido en la terminal y me di cuenta de que el problema no era nada de eso: el DNS de mi equipo, desde el día que lo compré, había sido siempre el servidor por defecto que me había impuesto mi ISP.

**El DNS por defecto de tu ISP no está diseñado para ser rápido. Está diseñado para "resolver, y nada más".**

## La IP que el mundo entero despreció se convirtió en un acelerador de red

Mientras profundizaba en el tema, noté algo bastante interesante.

1.1.1.1: cuatro unos, la dirección más memorable de internet. Pero precisamente porque es tan fácil de recordar, incontables fabricantes de dispositivos y autores de tutoriales la usaron como marcador de posición en su documentación. Durante décadas, todo tipo de tráfico perdido del mundo entero ha estado chocando contra esta IP. El 1 de abril de 2018, Cloudflare anunció que convertiría esta "patata caliente" en un DNS público, con la promesa de no registrar nunca las IP ni vender datos.

**Lo que realmente me marcó de esta historia no fue lo ingenioso de Cloudflare, sino darme cuenta de que el DNS que llevaba años usando podría ser muchísimo más lento que 1.1.1.1.**

## El tiempo que te roba el DNS de tu ISP

Cuando indagué en cómo funciona realmente el DNS, vi que el problema era peor de lo que pensaba.

Una consulta DNS es el primer paso de cada petición web. Antes de cargar nada, el navegador tiene que traducir el nombre de dominio a una dirección IP: si ese paso tarda 200 milisegundos más, tu fibra rápida y tu router caro no importan en absoluto. Y la latencia del DNS por defecto de tu ISP suele ser entre 5 y 10 veces mayor que la de las opciones públicas de DNS.

Pero no es solo lento. Hay problemas aún peores:

* **Secuestradas hacia páginas de anuncios**: el DNS de tu ISP a veces redirige "amablemente" los dominios inexistentes a su propia página de búsqueda. Cada vez que veía esos anuncios emergentes, mi primer pensamiento era "esta página está llena de anuncios": nunca se me ocurrió que el problema fuera el DNS.
* **Cambiar el DNS y no obtener nada**: una vez seguí un tutorial en línea para cambiar mi DNS, pero al abrir una página después no cambió nada. Pensé que era inútil y lo revertí en silencio. Más tarde supe que no era inútil: mi caché DNS local seguía sirviendo los resultados antiguos. Me había faltado un paso.

## De "revolcar los ajustes del sistema" a "un solo comando"

¿Qué tan desanimante resulta cambiar el DNS a mano? En macOS, la ruta es: Ajustes del Sistema → Red → Wi-Fi → Detalles → DNS → clic en el más → escribir la IP → clic en Aceptar → clic en Aplicar. Siete pasos. Windows es todavía peor. Y con eso tampoco has terminado: todavía tienes que buscar "cómo vaciar la caché DNS".

Así que construí `x dns`, que comprime todo esto en cuatro comandos:

* **Ver lo que tienes**: `x dns current`: averigua de un vistazo qué servidor DNS estás usando.
* **Comparar tus opciones**: `x dns ls`: lista Alibaba, Cloudflare, Google, DNSPod y otros, cada uno etiquetado con la latencia medida localmente.
* **Cambio con un clic**: `x dns set`: elige la opción de menor latencia y pulsa Enter. El mismo comando funciona en macOS, Linux y Windows.
* **Efecto inmediato**: `x dns refresh`: vacía tu caché DNS local. Por eso mi cambio de DNS anterior no parecía hacer nada: solo había cambiado la configuración sin limpiar la caché.

---

El primer kilómetro de tu velocidad de red no debería verse frenado por un servidor DNS de tu ISP del que ni siquiera has oído hablar. Cambiar el DNS es una de esas tareas de "sé que debería hacerlo, pero lo voy aplazando para siempre": deja que cuatro comandos le pongan fin. Abre tu terminal, ejecuta `x dns current`: te apuesto a que en cuanto veas el resultado querrás cambiar.
