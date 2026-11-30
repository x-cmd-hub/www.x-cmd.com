---
url: /es/mod/gddy/domain.md
---
# x gddy domain

Gestión de dominios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gddy domain ls](#x-gddy-domain-ls) | ID de comprador cuyas dominios se van a recuperar |
| [x gddy domain available](#x-gddy-domain-available) | Determinar si el dominio especificado está disponible (se requieren al menos 20 dominios en la cuenta para usar esta API) |
| [x gddy domain info](#x-gddy-domain-info) | Recuperar los detalles del dominio especificado |
| [x gddy domain record](#x-gddy-domain-record) | gestión de registros |


### x gddy domain ls

ID de comprador cuyas dominios se van a recuperar


- **Uso**:

```sh
x gddy domain ls
```

### x gddy domain available

Determinar si el dominio especificado está disponible (se requieren al menos 20 dominios en la cuenta para usar esta API)


- **Uso**:

```sh
x gddy domain available <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de dominio cuya disponibilidad se va a comprobar |


### x gddy domain info

Recuperar los detalles del dominio especificado


- **Uso**:

```sh
x gddy domain info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de dominio cuyos detalles se van a recuperar |


### x gddy domain record

gestión de registros


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gddy domain record add](#x-gddy-domain-record-add) | Añadir los registros DNS especificados al dominio especificado |
| [x gddy domain record ls](#x-gddy-domain-record-ls) | Recuperar los registros DNS del dominio especificado con una UI interactiva |
| [x gddy domain record ll](#x-gddy-domain-record-ll) | Recuperar los registros DNS del dominio especificado en una tabla de terminal |
| [x gddy domain record edit](#x-gddy-domain-record-edit) | Editar el dominio especificado con el tipo y el nombre especificados |
| [x gddy domain record rm](#x-gddy-domain-record-rm) | Eliminar todos los registros DNS del dominio especificado con el tipo y el nombre especificados |


### x gddy domain record add

Añadir los registros DNS especificados al dominio especificado


- **Uso**:

```sh
x gddy domain record add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dominio al que se añadirán los registros DNS |


### x gddy domain record ls

Recuperar los registros DNS del dominio especificado con una UI interactiva


- **Uso**:

```sh
x gddy domain record ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dominio cuyos registros DNS se van a recuperar |


### x gddy domain record ll

Recuperar los registros DNS del dominio especificado en una tabla de terminal


- **Uso**:

```sh
x gddy domain record ll <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dominio cuyos registros DNS se van a recuperar |


### x gddy domain record edit

Editar el dominio especificado con el tipo y el nombre especificados


- **Uso**:

```sh
x gddy domain record edit <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dominio cuyos registros DNS se van a editar |


### x gddy domain record rm

Eliminar todos los registros DNS del dominio especificado con el tipo y el nombre especificados


- **Uso**:

```sh
x gddy domain record rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dominio cuyos registros DNS se van a eliminar |
