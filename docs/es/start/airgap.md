---
url: /es/start/airgap.md
---

# Instalación en redes aisladas

Para instalar x-cmd sin acceso a internet tienes dos opciones:

- **Opción 1**: despliegue por SSH con un solo clic (x-cmd ya está instalado en la máquina externa)
- **Opción 2**: paquete de instalación manual (x-cmd no está instalado en la máquina externa)

## Opción 1: despliegue por SSH con un solo clic

Si ya usas x-cmd, este es el método más rápido.

::::ol
:::li Ejecuta el comando de despliegue
Envía desde la máquina externa al destino interno:

```bash
x ssh setup user@hostname
```

Esto se encarga de todo automáticamente: empaqueta el código de x-cmd → lo sube por SSH/SCP → ejecuta la instalación → configura la carga al arrancar.
:::

:::li Verifica la instalación
Entra por SSH en la máquina de destino y comprueba:

```bash
ssh user@hostname
x version
```
:::
::::

:::tip Requisitos previos
- La máquina externa tiene x-cmd instalado
- Puedes entrar por SSH en la máquina de destino
- Solo se transfiere el código, **no** las configuraciones personalizadas
:::

## Opción 2: paquete de instalación manual

Si todavía no tienes x-cmd, o no puedes entrar por SSH en las máquinas internas, usa el paquete de instalación.

::::ol
:::li Descarga, transfiere e instala
Descarga en la máquina externa, transfiere a la interna e instala:

```bash
# 1. Descargar en la máquina externa
curl --fail -L https://raw.githubusercontent.com/x-cmd/release/main/dist/latest.tgz > latest.tgz

# 2. Copiar latest.tgz a la máquina interna y luego extraer e instalar
mkdir -p ./tmp/latest
tar -zxf latest.tgz -C ./tmp/latest/
./tmp/latest/mod/boot/lib/setup-x-cmd.sh
```
:::

:::li Verifica la instalación
Recarga la configuración del shell:

```bash
source ~/.bashrc
x version
```
:::
::::

## Comparación

| Aspecto | Opción 1: despliegue por SSH | Opción 2: paquete manual |
|--------|-------------------------|--------------------------|
| Requisito previo | La máquina externa **tiene** x-cmd | La máquina externa **no necesita** x-cmd |
| Red | Requiere SSH | Totalmente sin conexión |
| Pasos | Un comando | Descargar → Transferir → Extraer → Instalar |
| Caso de uso | Máquinas internas accesibles por SSH | Entornos completamente aislados |

## Funciones disponibles tras la instalación

Las siguientes funciones funcionan totalmente sin conexión:

::::ul
:::li Experiencia en el shell
Personalización de [theme](/es/mod/theme.md), completado inteligente con Tab, resaltado de sintaxis, historial mejorado, salto rápido de directorio
:::

:::li Herramientas de archivos y sistema
Listado de archivos mejorado ([ls](/es/mod/ls.md)), operaciones de ruta ([path](/es/mod/path.md)), visualización de procesos ([ps](/es/mod/ps.md)), uso de disco ([df](/es/mod/df.md))
:::

:::li Herramientas de desarrollo
Mejoras de Git ([git](/es/mod/git.md)), configuración de Git ([gitconfig](/es/mod/gitconfig.md)), hooks de Git ([githook](/es/mod/githook.md)), atajos de Docker ([docker](/es/mod/docker.md))
:::

:::li IA y LLM local
Soporte para marcos de LLM locales ([llmf](/es/mod/llmf.md)) — llama a modelos open source desplegados localmente
:::
::::

:::warning Funciones limitadas
Estas necesitan acceso a internet:
- Instalación de paquetes ([env](/es/mod/env.md), [install](/es/mod/install.md))
:::

## Lecturas adicionales

- [Primeros pasos con los módulos](/es/mod/get-started.md) — Aprende sobre los módulos de x-cmd
- [Módulo theme](/es/mod/theme.md) — Configura la apariencia del terminal
- [Módulo llmf](/es/mod/llmf.md) — Soporte para marcos de LLM locales
