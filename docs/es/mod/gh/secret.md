---
url: /es/mod/gh/secret.md
---
# x gh secret

gestión de GitHub secrets

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh secret ls](#x-gh-secret-ls) | Listar secretos |
| [x gh secret set](#x-gh-secret-set) | Crear o actualizar secretos |
| [x gh secret rm](#x-gh-secret-rm) | Eliminar secretos |


### x gh secret ls

Listar secretos


- **Ejemplos**:

Enumerar los secretos de la organización x-cmd

```sh
x gh secret ls --org x-cmd
```

- **Uso**:

```sh
x gh secret ls
```

### x gh secret set

Crear o actualizar secretos


- **Ejemplos**:

Crear o actualizar secretos de action de la organización &lt;org_name&gt;

```sh
x gh secret set --org <org_name> <secret_name>=<secret_value>
```

Crear o actualizar secretos de action del repositorio &lt;owner/repo&gt;

```sh
x gh secret set --repo <owner/repo> <secret_name>=<secret_value>
```

Establecer varios secretos importados del archivo ".env" como secretos de action del repositorio &lt;owner/repo&gt;

```sh
x gh secret set --repo <owner/repo> --file .env
```

- **Uso**:

```sh
x gh secret set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Secretos de destino. &lt;secret_name&gt;=&lt;secret_value&gt; |


### x gh secret rm

Eliminar secretos


- **Uso**:

```sh
x gh secret rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombres de los secretos |
