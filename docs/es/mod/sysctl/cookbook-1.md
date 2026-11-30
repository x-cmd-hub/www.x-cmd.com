---
url: /es/mod/sysctl/cookbook-1.md
---

# x sysctl | Visor avanzado de parámetros del kernel

`sysctl` es el comando para ver y modificar los parámetros del kernel, pero la salida del comando nativo es verbosa y difícil de leer. **x sysctl** ofrece una interfaz interactiva más intuitiva y hace que inspeccionar los parámetros del kernel sea sencillo y eficiente.

## Inicio rápido

### Navegación interactiva (por defecto)

```bash
x sysctl
```

Abre una interfaz TUI interactiva en la terminal:
- Navega con las flechas del teclado
- Muestra en tiempo real los nombres de los parámetros y sus valores actuales
- Pulsa `q` para salir

### Buscar parámetros concretos

```bash
x sysctl fz
```

Abre la búsqueda interactiva de fzf:
- Escribe palabras clave para filtrar en tiempo real (p. ej. `vm` para los parámetros relacionados con la VM)
- Admite búsqueda difusa
- Pulsa Enter para ver los detalles del parámetro seleccionado

### Procesamiento con scripts (formato TSV)

```bash
x sysctl --tsv
```

Salida en formato TSV, adecuada para scripts:
```
vm.swapusage	kern.osrevision	hw.memsize
...
```

## Escenarios habituales

### Ver los parámetros de memoria

```bash
x sysctl fz
# Después escribe: memsize
```

Encuentra rápido los parámetros de memoria como `hw.memsize`, `hw.memsize_usable`.

### Consultar la versión del sistema

```bash
x sysctl | grep kern.osrelease
```

### Exportar todos los parámetros a un archivo

```bash
x sysctl --tsv > sysctl_all.txt
```

## Comparación de formatos de salida

| Formato | Comando | Caso de uso |
|---------|---------|-------------|
| **TUI** | `x sysctl` | Navegación interactiva |
| **TSV** | `x sysctl --tsv` | Procesamiento con scripts |
| **CSV** | `x sysctl --csv` | Importación en hojas de cálculo |
| **Raw** | `x sysctl --raw` | Formato en bruto |

## Comparación con el sysctl nativo

| Función | sysctl nativo | x sysctl |
|---------|----------------|----------|
| Navegación interactiva | ❌ | ✅ Interfaz TUI |
| Búsqueda difusa | ❌ | ✅ Compatible con fzf |
| Salida estructurada | ❌ | ✅ TSV/CSV |
| Ver todos los parámetros | `sysctl -a` | `x sysctl --tsv` |

## Notas

- **Modo de solo lectura**: x sysctl sirve principalmente para ver parámetros; para modificarlos sigue haciendo falta el `sysctl` nativo
- **Permisos**: algunos parámetros sensibles requieren privilegios de root para verse
- **macOS frente a Linux**: los nombres de los parámetros difieren, x sysctl se adapta automáticamente
