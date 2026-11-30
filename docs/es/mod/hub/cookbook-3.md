---
url: /es/mod/hub/cookbook-3.md
---

# Autoalojar x hub

hub es el servicio de sincronización y compartición en la nube de [x-cmd](https://x-cmd.com). x-cmd incluye un **paquete de autoalojamiento**: despliega el backend y el frontend de x-hub en tu propia cuenta de Cloudflare y todos los datos se quedan dentro de tu cuenta de CF (D1 / R2 / KV).

::: info Ventajas del autoalojamiento
- **El plan gratuito basta**: el plan gratuito de Cloudflare más la cuota gratuita de R2 (10 GB de almacenamiento) cubren el uso diario de personas y equipos pequeños
- **Tus datos se quedan en tu cuenta**: cada recurso se crea bajo tu propia cuenta de CF, visible y gestionable desde el panel en todo momento
:::

## 1. Requisitos previos

::::ol
:::li Tener una cuenta de Cloudflare
El plan gratuito sirve. Si no tienes una, regístrate en [dash.cloudflare.com](https://dash.cloudflare.com).
:::

:::li Activar el almacenamiento R2 (una sola vez, unos 1 minuto)
hub guarda sus archivos en R2, así que una cuenta nueva necesita activarlo una vez — y después no volverás a pensar en ello:

1. Inicia sesión en [dash.cloudflare.com](https://dash.cloudflare.com) y en la barra lateral izquierda abre **Storage & Databases → R2 Object Storage**
2. Sigue las indicaciones para activarlo. — **La cuota gratuita incluye 10 GB de almacenamiento y 1 millón de operaciones de Clase A al mes, más que suficiente para uso personal**
:::
::::

## 2. Inicio rápido

```bash
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```

::: tip ¿Quieres revisar el script antes o te da problemas la descarga?
Descarga el paquete para tu plataforma (`vX.Y.Z_<os>_<arch>.tar.gz`) desde [Releases](https://github.com/x-cmd-hub/x-hub/releases), extráelo y ejecuta `bash deploy.sh` — el resto del flujo es idéntico.
:::

## 3. Verificación tras el despliegue

```bash
# Comprobación de salud del backend (la URL se imprime al terminar el despliegue)
curl https://<worker-url>/ping
# debería devolver {"ping":"pong"}

# Frontend: abre en el navegador la URL de Pages que se imprime al final del despliegue
```

Si ambas comprobaciones pasan, el despliegue está completo — lee el resto de las secciones cuando las necesites.

## ¿No puedes abrir un navegador para iniciar sesión? (Contenedores / Servidores)

Un despliegue normal abre el navegador para que inicies sesión en Cloudflare y autorices; los contenedores / VMs / servidores no tienen navegador, así que cambia a un **token de API**.

::::ol
:::li Abrir la página de gestión de tokens
Inicia sesión en [dash.cloudflare.com](https://dash.cloudflare.com) → barra lateral izquierda **Manage Account → Account API Tokens** → **Create Token** en la esquina superior derecha.
:::

:::li Crear un token personalizado
Salta la lista de plantillas de arriba, baja hasta **Create Custom Token → Get started** y dale un nombre al token (por ejemplo, `x-hub-deploy`).
:::

:::li Establecer los permisos
La forma rápida: elige **Read/Write all resources** (lectura y escritura completas). El token es temporal — bórralo cuando termines el despliegue (ver la nota de abajo).
:::

:::li Generar y usar el token
Tras crear el token, copia el token de API (solo se muestra una vez). Después, en el contenedor / en la VM:

```bash
export CLOUDFLARE_API_TOKEN=<your-token>
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```
:::
::::

:::details Avanzado: permisos de mínimo privilegio
¿Prefieres no conceder acceso completo? En la sección Permissions, añade cada fila de esta tabla (la última solo hace falta con un dominio propio):

| # | Ámbito | Recurso | Acción |
|---|-------|----------|--------|
| 1 | Account | Workers Scripts | Edit |
| 2 | Account | Workers KV Storage | Edit |
| 3 | Account | Workers R2 Storage | Edit |
| 4 | Account | D1 | Edit |
| 5 | Account | Pages | Edit |
| 6 (optional) | Zone | Workers Routes | Edit |

Falta cualquier fila, el paso correspondiente falla con un error de permisos (sin D1, por ejemplo, no hay base de datos).
:::

::: warning
Un token filtrado equivale a permisos de cuenta filtrados. Revoca o bórralo desde la página de gestión de tokens cuando termines.
:::

## 4. Configuración personalizada

Antes de desplegar, edita `deploy.conf` dentro del paquete (luego vuelve a ejecutar `bash deploy.sh` para aplicarlo):

| Opción | Por defecto | Descripción |
|--------|---------|-------------|
| `WORKER_NAME` | `hub` | Nombre del servicio Worker del backend (letras minúsculas, dígitos y guiones) |
| `SHARE_DOMAIN` | vacío | Dominio raíz alojado en Cloudflare; déjalo vacío = se preguntará durante el despliegue |
| `PAGES_PROJECT` | vacío | Nombre del proyecto Pages del frontend; déjalo vacío = se preguntará durante el despliegue (por defecto `x-hub-web`) |
| `TRAFFIC_LIMIT_BYTES` | `1073741824` | Límite mensual de tráfico por usuario (1 GB) |
| `R2_BUCKET` | `x-hub-files` | Nombre del bucket de R2 (se reutiliza un bucket existente con el mismo nombre) |
| `D1_NAME` | `x-hub-db` | Nombre de la base de datos D1 (se reutiliza una base de datos existente con el mismo nombre) |

### Sobre el dominio (SHARE_DOMAIN)

**Por qué configurar un dominio**: lo único que afecta es la **compartición por subdominio** — una vez configurado, cada usuario obtiene una página personal de compartición en `username.your-domain` (por ejemplo, `alice.example.com`). Esto requiere asociar al Worker una ruta wildcard `*.domain`, y eso solo funciona con un dominio alojado en Cloudflare; `workers.dev` no lo admite. Un dominio propio además da direcciones más limpias (`api.domain` / `hub.domain`) y elimina la dependencia de dominios públicos como `workers.dev` / `pages.dev` (bloqueados en algunas redes).

**Sin dominio**: todo funciona. El backend se ejecuta en `<worker>.workers.dev` y el frontend en `<project>.pages.dev`; la sincronización, los archivos, la compartición por ruta mediante `/s/:id` y todas las demás funciones básicas funcionan bien — solo falta la compartición por subdominio. Si compras un dominio más adelante, alójalo en Cloudflare, define `SHARE_DOMAIN` y vuelve a ejecutar `bash deploy.sh` para activarlo.

**Con dominio**: primero aloja el dominio en Cloudflare (panel → Add a Site y sigue las indicaciones para apuntar los nameservers del registrador a los que asigne CF), después define `SHARE_DOMAIN` con el dominio raíz — el script de despliegue configura la ruta wildcard y las direcciones de subdominio automáticamente.

## 5. Actualización

Descarga el paquete nuevo desde [Releases](https://github.com/x-cmd-hub/x-hub/releases), extráelo y vuelve a ejecutar el despliegue en el directorio nuevo:

```bash
tar -xzf vX.Y.Z_<os>_<arch>.tar.gz
cd vX.Y.Z_<os>_<arch>
bash deploy.sh    # cuando se detecte el Worker existente, elige "update code" — todos los datos se conservan
```

No hay problema si el directorio nuevo no tiene la configuración anterior: el script encuentra automáticamente el despliegue existente en tu cuenta y reutiliza todos los recursos.

## 6. FAQ

:::details Errores CORS en el frontend {open}
Comprueba que `ALLOWED_ORIGINS` en el `wrangler.toml` del directorio de despliegue incluye el dominio del frontend; añádelo si falta y vuelve a ejecutar `bash deploy.sh`.
:::

:::details El enlace de verificación por email devuelve 404 {open}
Ejecuta `grep FRONT_END_URL wrangler.toml`; el valor debería ser `https://<pages-project>.pages.dev` (la dirección del frontend, no la de la API). Corrígelo si hace falta y vuelve a ejecutar `bash deploy.sh`.
:::

:::details Error de R2 10042 / activar R2 {open}
R2 todavía no está activado en tu cuenta de CF: panel → R2 Object Storage → actívalo y vuelve a ejecutar el script de despliegue.
:::

## Soporte y comentarios

- Informa de problemas: [Issues](https://github.com/x-cmd-hub/x-hub/issues)
- Más documentación en `deploy/docs/` y `docs/` dentro del paquete de despliegue
