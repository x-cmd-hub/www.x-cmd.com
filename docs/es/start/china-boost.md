---
url: /es/start/china-boost.md
---

# Optimización de la experiencia de usuario en China

<a href="https://gitee.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/Gitee-x--cmd%2Fx--cmd-blue?logoColor=C71D23&style=flat&colorA=18181B&colorB=107fbc&logo=gitee"
    alt="Gitee:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>
<a href="https://gitcode.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/GitCode-x--cmd%2Fx--cmd-blue?logoColor=DA203E&style=flat&colorA=18181B&colorB=107fbc&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGAAAABgCAMAAADVRocKAAAAPFBMVEUAAADbIEDaID7aID/bID7fIEDaID7bIEDaID7aID7bID7cIEDbID3aID/aID/aID/YID3aID7dID7aID5zWHPKAAAAE3RSTlMAIN+/7xCfQGCAkDBwz69QcM9vGOdDSAAAArBJREFUaN7tmdtS7SAMhoEknArtUt7/XbfjdmbrsiQE2gtn+905o3+aIwHN/4d9w9yBPYqvrn3gYE+BrhMv3rUTqj+uUE/Q+qAPS+oUoUm4aKflE7YR0Ns1eRlM+owfrmlwUZlaaFp2TZxesenBx3D0c5vD01h4apul0oi+a/Pssv6GbYV4s36rUnywLRKk+K/C1ipp9fP2vVQ5A14nD9YY1Bh41U2f92i/fHOKScBzTXMBg9hxmjnknvXIhK9HJTr3/rPby2Y+KM8G+iMvnv5qSFBbwzfN80M+DKfAujMDMvA1MVZRQduQgTCYAdvpSZn0KUlR1QLRKC2A5Up03oCx0QP4wuYs8mNrnbOeshfqh7NRoBXRTjn/0yN0qQPpZgcM3OyAuduB7W4HDnUXU0zewwc+pxI2UuXYserntzaEXMJom/nZiw/ukS8iOUJ14q7z0p4hNpyyCWlQAD9UZJLwR1moaJmd2D57SFNLBlgPwoQHXBTc+MJCOGzhYAxYuSllHPX7wDDkYQup38nC+85ehwKF/Y8iI0HhKMkDsG0R+nu1+hlvC2XvF9LWrSKdId+byaRZGjUF0J12WSHKdYntWa4XLXC2O2Homv3HdgdAuiYJ/V7GSQMvPZWwVkedegdmSCJdsCE+OtmZrtRXZiCQ+oYm3/OA341w0+o79hNt4y3o9Z18kDwU+gE7w5o9bTMp8itun4XZ0fQv3WjZKv4HBMVLtBBeizP/4Qj7+PNpaR2ghN4jxflHodWvJJA/XWPIHiUD6h+Ya5NA5xw2gSx2y/L79a0WnJU6fl2ft7Cuf6cFZ9WNr9eXSbP6MDod41yYknqR1b73M6w7kUm9B2pMQJj6Z7hTyuuJIKvjHswCNlf+4wuZVWz050ZcjmQugkJJO1SHf88E8DluZH75CfwBt54WqcTQWY8AAAAASUVORK5CYII="
    alt="GitCode:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>

Para que la experiencia de los usuarios dentro de China sea buena, se ha hecho bastante trabajo:

::::ul
:::li Soporte bilingüe chino-inglés
Además de los logs, todos los documentos de ayuda y las demostraciones ofrecen versiones bilingües en chino e inglés para facilitar la comprensión y el uso. El idioma predeterminado cambia automáticamente según el idioma del entorno.

Para facilitar la resolución de problemas, los logs se registran siempre en inglés. Como las soluciones pueden abarcar varios idiomas, usar logs en inglés te garantiza obtener resultados de búsqueda más completos cuando buscas soluciones, sin importar en qué idioma estés buscando: basta con pegar los logs en inglés para no dejarte ninguna solución posible fuera.
:::

:::li Aceleración mediante espejos en China
Todos los archivos de metadatos de índice publicados se distribuyen también en China al mismo tiempo, lo que garantiza velocidades de descarga más rápidas para los recursos que necesitas.
:::

:::li Publicación de paquetes binarios en dos plataformas
Los paquetes binarios se publican en GitHub a nivel internacional y, al mismo tiempo, también se publican en el ámbito nacional en codeberg.org o NPM, para que los usuarios chinos también puedan disfrutar de descargas de alta velocidad.
:::

:::li Empaquetado y alojamiento de recursos
Para los recursos externos reempaquetados, como [tldr](/es/mod/tldr.md), se proporcionan espejos para la región de China que mejoran aún más la velocidad de descarga.
:::

:::li Comodas herramientas para configurar espejos y proxies
Módulos como [apt](/es/mod/apt.md), [apk](/es/mod/apk.md) y [brew](/es/mod/brew.md) ofrecen subcomandos de espejo para configurar fuentes de espejo nacionales (como la de Tsinghua) sin tener que editar manualmente los archivos de configuración, lo que simplifica el proceso. Además, los subcomandos de proxy dentro de los módulos permiten establecer con facilidad proxies específicos para cada aplicación.
:::
::::

## ¿Cómo comprobar si la optimización está activada?

En general, <u>la optimización de la experiencia se activa automáticamente durante la instalación de X-CMD, detectando la red y la configuración actual del entorno</u>. Si no está activada, puedes comprobarlo con los siguientes métodos.

::::ul
:::li Configuración del idioma
**Los documentos de ayuda, la información de datos y las sugerencias priorizan el chino**: controlado por el módulo `lang`

```sh
# Ver el idioma preferido actual
x lang get
# Fijar el idioma preferido en chino
x lang use zh
```
:::

:::li Configuración de la fuente de descarga
**Los paquetes binarios de X-CMD, la información externa y los archivos de índice usan espejos de descarga nacionales**: controlado por el módulo `websrc`

```sh
# Ver la fuente de descarga actual
x websrc
# Fijar la fuente de descarga en el espejo nacional
x websrc use cn
```
:::
::::

## Seguimos trabajando

Algunos códigos internos de software que apuntan a fuentes de descarga (como las descargas de plugins de Terraform) pueden tener problemas de acceso. Aunque esto se puede resolver modificando el código fuente y recompilando, o haciendo cambios a nivel de sistema en los certificados y en las redirecciones, esos métodos son demasiado invasivos y por eso no se aplican por ahora.

Por ejemplo, [asdf](/es/mod/asdf.md) depende de github. Además de establecer el proxy del entorno de shell actual mediante `http_proxy`, también puedes usar el comando `x asdf proxy set` para fijar el proxy de asdf. En el futuro, cuando uses `x asdf`, x-cmd leerá automáticamente el archivo de configuración del proxy y utilizará asdf a través de él.

## Únete a la conversación

Todavía hay mucho margen de mejora en la cadena de suministro de software de China. Todo el mundo es bienvenido a unirse al grupo de WeChat para participar en las conversaciones.

<table>
    <thead>
        <tr>
            <th class="text-center! table-border-right">Intercambio de usuarios de x-cmd</th>
            <th class="text-center! table-border-right">oh my x</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="w-50% table-border-right"><img src="/image/start/qywx.webp" alt="qywx-qrcode" class="m-auto"></td>
            <td class="w-50% table-border-right"><img src="/imgs/wechat_qrcode.webp" alt="wechat-qrcode" class="m-auto"></td>
        </tr>
        <tr>
            <td class="table-border-right">Escanea para añadir al asistente y completa la verificación para unirte al grupo de usuarios de x-cmd y compartir experiencias de uso y buenas prácticas</td>
            <td class="table-border-right">La cuenta de suscripción de x-cmd publica con regularidad nuevos artículos del sitio web oficial de x-cmd</td>
        </tr>
    </tbody>
</table>
