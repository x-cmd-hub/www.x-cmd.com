---
url: /es/mod/git/part.md
---
# x git part

gestión de repositorios parciales

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x git part cl](#x-git-part-cl) | Clonar dispersamente el repositorio git. Solo incluir todos los archivos del nivel superior |
| [x git part ls](#x-git-part-ls) | alias abreviado de `git ls-tree`. lista el contenido del objeto de árbol |
| [x git part set](#x-git-part-set) | alias abreviado de `x git part checkout set`. Especifica los archivos y directorios para el checkout parcial |
| [x git part add](#x-git-part-add) | alias abreviado de `x git part checkout add`. Añade archivos o carpetas para el checkout parcial |
| [x git part checkout](#x-git-part-checkout) | gestión del checkout parcial. envoltorio de 'git sparse-checkout' |


### x git part cl

Clonar dispersamente el repositorio git. Solo incluir todos los archivos del nivel superior


- **Uso**:

```sh
x git part cl|clone <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | url del repositorio remoto |


### x git part ls

alias abreviado de `git ls-tree`. lista el contenido del objeto de árbol


- **Uso**:

```sh
x git part ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | especificar la referencia. por defecto es HEAD |


### x git part set

alias abreviado de `x git part checkout set`. Especifica los archivos y directorios para el checkout parcial


- **Uso**:

```sh
x git part set <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | archivo o directorio |


### x git part add

alias abreviado de `x git part checkout add`. Añade archivos o carpetas para el checkout parcial


- **Uso**:

```sh
x git part add <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | archivo o directorio |


### x git part checkout

gestión del checkout parcial. envoltorio de 'git sparse-checkout'


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x git part checkout init](#x-git-part-checkout-init) | Inicializar el checkout parcial |
| [x git part checkout ls](#x-git-part-checkout-ls) | listar archivos o carpetas del checkout parcial |
| [x git part checkout set](#x-git-part-checkout-set) | Configurar los archivos y directorios del checkout parcial |
| [x git part checkout add](#x-git-part-checkout-add) | Añadir archivos o carpetas para el checkout parcial |
| [x git part checkout disable](#x-git-part-checkout-disable) | Desactivar el modo de checkout parcial. Volver al modo de repositorio completo |
| [x git part checkout reapply](#x-git-part-checkout-reapply) | volver a aplicar el modo de checkout parcial |


### x git part checkout init

Inicializar el checkout parcial


- **Uso**:

```sh
x git part checkout|co init
```

### x git part checkout ls

listar archivos o carpetas del checkout parcial


- **Uso**:

```sh
x git part checkout|co ls
```

### x git part checkout set

Configurar los archivos y directorios del checkout parcial


- **Uso**:

```sh
x git part checkout|co set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de archivo o directorio. [ por defecto todos los archivos y directorios ] |


### x git part checkout add

Añadir archivos o carpetas para el checkout parcial


- **Uso**:

```sh
x git part checkout|co add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | archivo o directorio |


### x git part checkout disable

Desactivar el modo de checkout parcial. Volver al modo de repositorio completo


- **Uso**:

```sh
x git part checkout|co disable
```

### x git part checkout reapply

volver a aplicar el modo de checkout parcial


- **Uso**:

```sh
x git part checkout|co reapply
```