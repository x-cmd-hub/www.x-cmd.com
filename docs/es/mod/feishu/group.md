---
url: /es/mod/feishu/group.md
---
# x feishu group

Listar los grupos de Feishu, obtener información del grupo y de los miembros

## Ejemplos

Listar los grupos de Feishu

```sh
x feishu group ls
```

Obtener información del grupo especificado

```sh
x feishu group info --chatid <chat_id>
```

Listar grupos en formato JSON

```sh
x feishu group ls --json
```

Listar los miembros del grupo especificado

```sh
x feishu group member ls --chatid <chat_id>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x feishu group ls](#x-feishu-group-ls) | Listar los grupos de Feishu |
| [x feishu group info](#x-feishu-group-info) | Obtener información básica del grupo especificado |
| [x feishu group member](#x-feishu-group-member) | Listar los miembros del grupo especificado |


### x feishu group ls

Listar los grupos de Feishu


- **Ejemplos**:

Listar todos los grupos de Feishu

```sh
x feishu group ls
```

Listar grupos en formato JSON

```sh
x feishu group ls --json
```

Ordenar por fecha de creación ascendente

```sh
x feishu group ls --sort ByCreateTimeAsc
```

- **Uso**:

```sh
x feishu group ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--sort` &lt;type&gt; | Tipo de ordenación |
| `--page` &lt;size&gt; | Tamaño de página |
| `--json` | Mostrar en formato JSON |


### x feishu group info

Obtener información básica del grupo especificado


- **Ejemplos**:

Obtener información del grupo especificado

```sh
x feishu group info --chatid <chat_id>
```

Obtener información del grupo en formato JSON

```sh
x feishu group info --chatid <chat_id> --json
```

- **Uso**:

```sh
x feishu group info [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | chat_id del grupo (se puede obtener con `x feishu group ls`) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Mostrar en formato JSON |


### x feishu group member

Listar los miembros del grupo especificado


- **Ejemplos**:

Listar los miembros del grupo especificado

```sh
x feishu group member ls --chatid <chat_id>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x feishu group member ls](#x-feishu-group-member-ls) | Listar los miembros del grupo especificado |


### x feishu group member ls

Listar los miembros del grupo especificado


- **Ejemplos**:

Listar los miembros del chat_id de grupo especificado

```sh
x feishu group member ls --chatid <chat_id>
```

Listar los miembros del grupo en formato JSON

```sh
x feishu group member ls --chatid <chat_id> --json
```

- **Uso**:

```sh
x feishu group member ls [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | chat_id del grupo (se puede obtener con `x feishu group ls`) |
| `--page` &lt;size&gt; |  | Tamaño de página (máx. 100) |
| `--id-type` &lt;type&gt; |  | Tipo de ID de miembro (open_id / union_id / user_id, predeterminado open_id) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Mostrar en formato JSON |
