---
url: /es/mod/clawhub.md
---
# x clawhub

ClawHub es el mercado de habilidades proporcionado por el equipo de OpenClaw, que ofrece una colección seleccionada de paquetes de habilidades de calidad.

El módulo clawhub es el envoltorio CLI ligero de x-cmd para la API de la plataforma ClawHub, que le permite buscar, ver, descargar, publicar y administrar paquetes de habilidades.


::: tip Los usuarios de China se aceleran por defecto mediante un sitio espejo (cn.clawhub-mirror.com) operado por Huoshang Engine.
El espejo puede experimentar retrasos de sincronización: las habilidades recién publicadas podrían no estar disponibles temporalmente.

Para volver al sitio principal, ejecute `x clawhub --cfg endpoint="https://clawhub.ai"`.
:::

::: tip
Ejecute `x clawhub login` primero para usar funciones que requieren autenticación, como publicar
:::

::: tip
API de ClawHub - https://clawhub.ai/api/v1/openapi.json
:::


## Ejemplos

Explorar las habilidades más recientes

```sh
x clawhub explore
```

Ver las 10 habilidades más populares

```sh
x clawhub explore --sort trending --limit 10
```

Buscar habilidades que contengan http

```sh
x clawhub search "http"
```

Ver los detalles de la habilidad

```sh
x clawhub skill get ontology
```

Descargar el paquete de habilidades a un archivo

```sh
x clawhub download ontology -o ./ontology.zip
```

Iniciar sesión con token

```sh
x clawhub login clh_xxxx
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x clawhub --cfg](/es/mod/clawhub/--cfg.md) | Gestionar los elementos de configuración (ver/establecer/eliminar) |
| [x clawhub --cur](/es/mod/clawhub/--cur.md) | Ver los valores de configuración efectivos actualmente |
| [x clawhub login](/es/mod/clawhub/login.md) | Iniciar sesión en la cuenta de ClawHub |
| [x clawhub logout](/es/mod/clawhub/logout.md) | Cerrar sesión en la cuenta de ClawHub |
| [x clawhub whoami](/es/mod/clawhub/whoami.md) | Ver la información de la cuenta conectada actualmente |
| [x clawhub account](/es/mod/clawhub/account.md) | Gestión de cuentas (whoami/login/logout) |
| [x clawhub explore](/es/mod/clawhub/explore.md) | Explorar las habilidades más recientes |
| [x clawhub search](/es/mod/clawhub/search.md) | Buscar en el mercado de habilidades de ClawHub |
| [x clawhub skill](/es/mod/clawhub/skill.md) | Gestión de habilidades (buscar/obtener/publicar/eliminar/transferir) |
| [x clawhub download](/es/mod/clawhub/download.md) | Descargar un paquete de habilidades |
| [x clawhub check](/es/mod/clawhub/check.md) | Comprobar el directorio local de habilidades para detectar problemas antes de publicar |
| [x clawhub preview](/es/mod/clawhub/preview.md) | Crear una vista previa de publicación de la habilidad en /tmp |
| [x clawhub publish](/es/mod/clawhub/publish.md) | Flujo completo de publicación (check -&gt; preview -&gt; upload) |
