---
url: /es/mod/hub/rag.md
---
# x hub rag

Base de conocimiento RAG — buscar, subir y gestionar documentos personales de conocimiento

## Ejemplos

Buscar respuestas en la base de conocimiento (por defecto mod + conocimiento personal).

```sh
x hub rag ask <question>
```

Buscar solo en la documentación oficial de módulos de x-cmd.

```sh
x hub rag ask <question> --scope mod
```

Subir un archivo e indexarlo para la búsqueda con IA (consume tokens).

```sh
x hub rag upload <file>
```

Listar los archivos subidos a la base de conocimiento.

```sh
x hub rag list
```

Mostrar el uso de tokens RAG de este mes.

```sh
x hub rag quota
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hub rag ask](#x-hub-rag-ask) | Buscar respuestas en la base de conocimiento. Por defecto busca en mod y en el conocimiento personal; el ámbito se puede especificar con --scope. |
| [x hub rag upload](#x-hub-rag-upload) | Subir un archivo e indexarlo para la búsqueda con IA. Consume tokens según el tamaño del archivo (~1 byte = 1 token). Se podrá buscar tras el siguiente ciclo de sincronización de AutoRAG (hasta 1 hora). La subida se rechaza por completo cuando la cuota de tokens es insuficiente. |
| [x hub rag list](#x-hub-rag-list) | Listar los archivos subidos a la base de conocimiento personal (listado plano). |
| [x hub rag delete](#x-hub-rag-delete) | Eliminar un archivo o directorio de la base de conocimiento (los directorios se eliminan de forma recursiva). Los tokens ya gastados en la indexación no se devuelven. |
| [x hub rag quota](#x-hub-rag-quota) | Mostrar el uso de tokens RAG de este mes, la cuota restante y la hora de reinicio. |


### x hub rag ask

Buscar respuestas en la base de conocimiento. Por defecto busca en mod y en el conocimiento personal; el ámbito se puede especificar con --scope.


- **Uso**:

```sh
x hub rag ask <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La pregunta que se buscará. |


### x hub rag upload

Subir un archivo e indexarlo para la búsqueda con IA. Consume tokens según el tamaño del archivo (~1 byte = 1 token). Se podrá buscar tras el siguiente ciclo de sincronización de AutoRAG (hasta 1 hora). La subida se rechaza por completo cuando la cuota de tokens es insuficiente.


- **Uso**:

```sh
x hub rag upload|put <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo que se Wants subir. |


### x hub rag list

Listar los archivos subidos a la base de conocimiento personal (listado plano).


- **Uso**:

```sh
x hub rag list|ls
```

### x hub rag delete

Eliminar un archivo o directorio de la base de conocimiento (los directorios se eliminan de forma recursiva). Los tokens ya gastados en la indexación no se devuelven.


- **Uso**:

```sh
x hub rag delete|rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del archivo o ruta del directorio que se eliminará. |


### x hub rag quota

Mostrar el uso de tokens RAG de este mes, la cuota restante y la hora de reinicio.


- **Uso**:

```sh
x hub rag quota
```