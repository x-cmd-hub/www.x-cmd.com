---
url: /es/mod/gh/repo-collaborator.md
---
# x gh repo collaborator

gestión de colaboradores del repositorio

## Ejemplos

Listar colaboradores del repositorio &lt;owner&gt;/&lt;repo&gt;

```sh
x gh repo collaborator ls --repo <owner>/<repo>
```

Añadir &lt;user&gt; como colaborador a &lt;org&gt;/&lt;repo&gt;. Y el permiso es push

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo collaborator ls](#x-gh-repo-collaborator-ls) | Interfaz interactiva muestra colaboradores del repositorio |
| [x gh repo collaborator ll](#x-gh-repo-collaborator-ll) | Listar colaboradores del repositorio |
| [x gh repo collaborator add](#x-gh-repo-collaborator-add) | Añadir colaborador del repositorio |
| [x gh repo collaborator edit](#x-gh-repo-collaborator-edit) | Editar el rol del colaborador del repositorio |
| [x gh repo collaborator rm](#x-gh-repo-collaborator-rm) | Eliminar colaborador del repositorio |
| [x gh repo collaborator invitation](#x-gh-repo-collaborator-invitation) | gestión de invitaciones del repositorio |


### x gh repo collaborator ls

Interfaz interactiva muestra colaboradores del repositorio


- **Uso**:

```sh
x gh repo collaborator|c ls
```

### x gh repo collaborator ll

Listar colaboradores del repositorio


- **Ejemplos**:

Listar los colaboradores de los repositorios del usuario actual

```sh
x gh repo collaborator ll --repo <repo>
```

Listar y mostrar los colaboradores del repositorio de organización &lt;org_path&gt;/&lt;repo&gt;

```sh
x gh repo collaborator ll --repo <org_path>/<repo>
```

- **Uso**:

```sh
x gh repo collaborator|c ll
```

### x gh repo collaborator add

Añadir colaborador del repositorio


- **Ejemplos**:

Añadir &lt;user&gt; como colaborador a &lt;org&gt;/&lt;repo&gt;. Y el permiso es push

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x gh repo collaborator|c add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |
| `#n` | ruta de inicio de sesión del usuario |


### x gh repo collaborator edit

Editar el rol del colaborador del repositorio


- **Ejemplos**:

Editar &lt;user&gt; como permiso de push del colaborador de &lt;org&gt;/&lt;repo&gt;

```sh
x gh repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x gh repo collaborator|c edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |


### x gh repo collaborator rm

Eliminar colaborador del repositorio


- **Uso**:

```sh
x gh repo collaborator|c rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |
| `#n` | ruta de inicio de sesión del usuario |


### x gh repo collaborator invitation

gestión de invitaciones del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gh repo collaborator invitation ls](#x-gh-repo-collaborator-invitation-ls) | Listar invitaciones del repositorio o del usuario actual |
| [x gh repo collaborator invitation edit](#x-gh-repo-collaborator-invitation-edit) | Editar el permiso de la invitación del repositorio |
| [x gh repo collaborator invitation accept](#x-gh-repo-collaborator-invitation-accept) | Aceptar la invitación para el usuario |
| [x gh repo collaborator invitation rm](#x-gh-repo-collaborator-invitation-rm) | Rechazar la invitación para el usuario |
| [x gh repo collaborator invitation cancel](#x-gh-repo-collaborator-invitation-cancel) | Cancelar la invitación emitida por el repositorio |


### x gh repo collaborator invitation ls

Listar invitaciones del repositorio o del usuario actual


- **Uso**:

```sh
x gh repo collaborator|c invitation ls
```

### x gh repo collaborator invitation edit

Editar el permiso de la invitación del repositorio


- **Uso**:

```sh
x gh repo collaborator|c invitation edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la invitación (obtener con `x gh repo collaborator invitation ls`) |


### x gh repo collaborator invitation accept

Aceptar la invitación para el usuario


- **Uso**:

```sh
x gh repo collaborator|c invitation accept <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la invitación (obtener con `x gh repo collaborator invitation ls`) |
| `#n` | ID de la invitación |


### x gh repo collaborator invitation rm

Rechazar la invitación para el usuario


- **Uso**:

```sh
x gh repo collaborator|c invitation rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la invitación (obtener con `x gh repo collaborator invitation ls`) |
| `#n` | ID de la invitación |


### x gh repo collaborator invitation cancel

Cancelar la invitación emitida por el repositorio


- **Uso**:

```sh
x gh repo collaborator|c invitation cancel <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la invitación (obtener con `x gh repo collaborator invitation ls`) |
| `#n` | ID de la invitación |
