---
url: /es/mod/keyring/cls.md
---
# x keyring cls

Listado de iCloud Keychain (solo macOS)


::: tip
Analiza la salida de `security dump-keychain` (la lista de búsqueda predeterminada incluye iCloud) y filtra igual que `ls`. Namespace actual por defecto; `-a` muestra todos.
:::


## Uso

```sh
x keyring cls [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | filtro de service opcional |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--ns`, `--namespace` | nombre del namespace (por defecto x-cmd-keyring, compartido entre dispositivos Apple) |
| `-a`, `--all` | listar todos los namespaces |
