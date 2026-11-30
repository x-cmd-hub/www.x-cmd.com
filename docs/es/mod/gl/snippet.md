---
url: /es/mod/gl/snippet.md
---
# x gl snippet

Gestión de fragmentos de código

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl snippet list](#x-gl-snippet-list) | Listar todos los snippets |
| [x gl snippet add](#x-gl-snippet-add) | Crear un nuevo snippet |
| [x gl snippet get](#x-gl-snippet-get) | Obtener un único snippet |
| [x gl snippet file](#x-gl-snippet-file) | Devuelve el contenido bruto del archivo como texto plano |
| [x gl snippet edit](#x-gl-snippet-edit) | Actualizar un snippet existente |
| [x gl snippet rm](#x-gl-snippet-rm) | Eliminar un snippet existente |
| [x gl snippet public](#x-gl-snippet-public) | Listar todos los snippets públicos |


### x gl snippet list

Listar todos los snippets


- **Uso**:

```sh
x gl snippet list|ls
```

### x gl snippet add

Crear un nuevo snippet


- **Uso**:

```sh
x gl snippet add
```

### x gl snippet get

Obtener un único snippet


- **Uso**:

```sh
x gl snippet get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del snippet a recuperar |


### x gl snippet file

Devuelve el contenido bruto del archivo como texto plano


- **Uso**:

```sh
x gl snippet file|f <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del snippet a recuperar |


### x gl snippet edit

Actualizar un snippet existente


- **Uso**:

```sh
x gl snippet edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del snippet a actualizar |


### x gl snippet rm

Eliminar un snippet existente


- **Uso**:

```sh
x gl snippet rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del snippet a eliminar |


### x gl snippet public

Listar todos los snippets públicos


- **Uso**:

```sh
x gl snippet public|p
```