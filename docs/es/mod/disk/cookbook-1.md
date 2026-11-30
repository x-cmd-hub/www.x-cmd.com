---
url: /es/mod/disk/cookbook-1.md
---

# ¿Los volúmenes APFS te confunden? x disk los agrupa por disco físico

Lo más molesto de `df` en macOS es cómo los contenedores APFS reparten un disco en varios volúmenes: df muestra cinco o seis puntos de montaje que suman más que la capacidad real del disco. ¿Qué disco está lleno? Ni siquiera puedes saberlo.

`x disk stat` agrupa por disco físico y fusiona automáticamente los volúmenes del mismo contenedor APFS, así que no tienes que calcular mentalmente qué volúmenes pertenecen al mismo disco. Mira de un vistazo el uso real de cada disco.

## Inicio rápido

```bash
x disk          # información del hardware + tabla de uso
```

![x disk](/es/image/mod/disk.1_1.webp)

Subcomandos habituales:

- **`x disk`**: información del hardware (modelo, estado SMART, tabla de particiones) + tabla de uso, la vista más completa
- **`x disk stat`**: solo el uso, agrupado por disco físico con los volúmenes APFS fusionados automáticamente
- **`x disk ls`**: lista todos los discos y particiones, con una estructura clara
- **`x disk mount`**: monta un dispositivo en un directorio concreto
- **`x disk umount`**: desmonta un sistema de archivos montado
- **`x disk device`**: lista o comprueba los dispositivos de bloque disponibles


## FAQ

### P: ¿Por qué df y x disk stat muestran capacidades distintas?

Por los contenedores APFS. APFS divide un disco físico en volúmenes Data, Home, VM y otros. `df` muestra cada volumen por separado, lo que lleva a contar dos veces. `x disk stat` agrupa por disco físico y fusiona automáticamente los volúmenes del mismo contenedor APFS, mostrando el uso real de cada disco.

### P: ¿Debería usar stat o ls?

- **`x disk stat`**: para el uso: cuán lleno está cada disco y cuánto queda, agrupado por disco físico
- **`x disk ls`**: para la estructura: qué particiones tiene cada disco, equivalente a `diskutil list` en macOS o `lsblk` en Linux
- **`x disk`** (por defecto): información del hardware y uso en una sola vista

### P: ¿Cómo expulso con seguridad una memoria USB?

`x disk eject` expulsa de forma segura los medios extraíbles. Sin argumentos expulsa todos los discos extraíbles. También puedes indicar un nombre de dispositivo (`/dev/disk3`) o una ruta de montaje (`/Volumes/USB`). En macOS usa `diskutil eject`, y en Linux prefiere `udisksctl`.
