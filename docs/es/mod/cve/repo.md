---
url: /es/mod/cve/repo.md
---
# x cve repo

Gestionar un clon local completo de CVEProject/cvelistV5 (obsoleto)

## Ejemplos

Clonar o descargar CVEProject/cvelistV5 en la caché local

```sh
x cve repo update
```

Entrar en el clon local de cvelistV5 (lo crea si no existe)

```sh
x cve repo cd
```

Imprimir el JSON sin procesar de un único id CVE desde el clon local

```sh
x cve repo info CVE-2024-0001
```

Imprimir todas las rutas de archivos JSON de CVE bajo el clon local

```sh
x cve repo all
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cve repo update](#x-cve-repo-update) | Clonar CVEProject/cvelistV5 en la caché local si falta; en caso contrario, hacer pull |
| [x cve repo cd](#x-cve-repo-cd) | Asegurar que el clon local exista y entrar en él |
| [x cve repo info](#x-cve-repo-info) | Imprimir el JSON sin procesar de un único id CVE desde el clon local |
| [x cve repo all](#x-cve-repo-all) | Listar todas las rutas de archivos JSON de CVE bajo el clon local |


### x cve repo update

Clonar CVEProject/cvelistV5 en la caché local si falta; en caso contrario, hacer pull


- **Uso**:

```sh
x cve repo update
```

### x cve repo cd

Asegurar que el clon local exista y entrar en él


- **Uso**:

```sh
x cve repo cd
```

### x cve repo info

Imprimir el JSON sin procesar de un único id CVE desde el clon local


- **Uso**:

```sh
x cve repo info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | id de CVE, p. ej. CVE-2024-0001 |


### x cve repo all

Listar todas las rutas de archivos JSON de CVE bajo el clon local


- **Uso**:

```sh
x cve repo all
```