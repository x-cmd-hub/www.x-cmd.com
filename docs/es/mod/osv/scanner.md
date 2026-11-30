---
url: /es/mod/osv/scanner.md
---
# x osv scanner

Buscar vulnerabilidades con osv-scanner

## Ejemplos

Analizar con osv-scanner proyectos de Python, Node.js y otros

```sh
x osv scanner project/dir/
```

Analizar con osv-scanner archivos concretos para comprobar los paquetes, como requirements.txt o package-lock.json

```sh
x osv scanner --lockfile requirements.txt
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x osv scanner scan](#x-osv-scanner-scan) | Analiza las dependencias de varios medios y las compara con la base de datos de OSV |
| [x osv scanner fix](#x-osv-scanner-fix) | [EXPERIMENTAL] Analiza un manifiesto y/o un archivo de bloqueo en busca de vulnerabilidades y sugiere cambios para corregirlas |


### x osv scanner scan

Analiza las dependencias de varios medios y las compara con la base de datos de OSV


- **Uso**:

```sh
x osv scanner scan
```

### x osv scanner fix

[EXPERIMENTAL] Analiza un manifiesto y/o un archivo de bloqueo en busca de vulnerabilidades y sugiere cambios para corregirlas


- **Uso**:

```sh
x osv scanner fix
```