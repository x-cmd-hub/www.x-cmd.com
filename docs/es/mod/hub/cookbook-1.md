---
url: /es/mod/hub/cookbook-1.md
---

# Sin USB, sin Git — scripts en la nube, x me:script.sh funciona en cualquier sitio

Terminaste un script en una máquina y en otra solo abres la terminal y ejecutas `x me:dev.sh` para seguir donde lo dejaste. Sin memoria USB, sin Git y sin fricción: siempre que la máquina tenga x-cmd, tu script está ahí esperándote.

Eso es lo que ofrece `x hub`: scripts en la nube, un comando para ejecutarlos.

## Inicio rápido

### Paso 1: iniciar sesión

```bash
x hub login
```

Permite iniciar sesión con GitHub o con WeChat. La cuenta se crea automáticamente en el primer uso.

### Paso 2: sube tu script

```bash
x hub file put example.sh me:example.sh
```

Sube el `example.sh` local a la nube con la ruta `me:example.sh` (`me:` es la abreviatura de tu nombre de usuario).

### Paso 3: descarga de la nube y ejecuta

```bash
x me:example.sh
```

x-cmd descarga el script de la nube y lo ejecuta localmente: se siente igual que ejecutar un script local.

## Preguntas frecuentes

### Q: ¿Cómo funciona la ruta de un archivo en la nube?

En `me:example.sh`, `me:` es la abreviatura de tu nombre de usuario, equivalente a `your-username:example.sh`. Cuando compartes con un compañero, sustituye `me` por tu nombre de usuario real (por ejemplo, `u-123456:example.sh`).

### Q: ¿Cómo puede un compañero ejecutar mi script si no tiene x-cmd?

Pídele que lo instale: un solo comando.

```bash
eval "$(curl https://get.x-cmd.com)"
```

Una vez instalado, puede ejecutar `x u-xxx:script.sh` con tu script.

### Q: ¿Cuál es la diferencia entre los archivos privados y los públicos?

Por defecto, las subidas son privadas (solo tú puedes verlas). Para compartirlas, añade `--public` al subir:

```bash
x hub file put --public example.sh me:example.sh
```

Nota: incluso con `--public`, solo tú puedes ejecutar `x me:script.sh`. Para que un compañero ejecute tu script, tienes que darle tu nombre de usuario.
