---
url: /es/mod/repo/wt.md
---
# x repo wt

Gestionar worktrees: crear o adjuntar (predeterminado), crear explícitamente, listar (ls), eliminar (rm); una envoltura fina solo de worktree, no hace fetch ni merge

## Ejemplos

Predeterminado: crear o adjuntar en feat/auth (nueva rama desde HEAD si no existe, en otro caso se adjunta)

```sh
x repo wt x-bash/repo feat/auth
```

Listar worktrees: bare + wt predeterminado + adicionales

```sh
x repo wt ls x-bash/repo
```

Eliminación ordenada mediante git worktree remove; nunca uses rm -rf directamente

```sh
x repo wt rm x-bash/repo feat/auth
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x repo wt create](#x-repo-wt-create) | Crear un worktree para &lt;id&gt; en &lt;branch&gt; (forma explícita); equivale al valor predeterminado x repo wt &lt;id&gt; &lt;branch&gt; |
| [x repo wt ls](#x-repo-wt-ls) | Listar todos los worktrees de &lt;id&gt; (bare + wt predeterminado + adicionales; el propio bare no aparece en git worktree list) |
| [x repo wt rm](#x-repo-wt-rm) | Eliminación ordenada del worktree de &lt;branch&gt; en &lt;id&gt;; usa git worktree remove y sincroniza el registro worktrees/ del bare; nunca uses rm -rf directamente |


### x repo wt create

Crear un worktree para &lt;id&gt; en &lt;branch&gt; (forma explícita); equivale al valor predeterminado x repo wt &lt;id&gt; &lt;branch&gt;


- **Uso**:

```sh
x repo wt create [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Id del repositorio; acepta una consulta difusa con / inicial |
| `#2` | Rama en la que crear o adjuntar el worktree; se crea desde HEAD si no existe, en otro caso se adjunta |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-h` | Mostrar la ayuda de create |


### x repo wt ls

Listar todos los worktrees de &lt;id&gt; (bare + wt predeterminado + adicionales; el propio bare no aparece en git worktree list)


- **Uso**:

```sh
x repo wt ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Id del repositorio; acepta una consulta difusa con / inicial |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-h` | Mostrar la ayuda de ls |


### x repo wt rm

Eliminación ordenada del worktree de &lt;branch&gt; en &lt;id&gt;; usa git worktree remove y sincroniza el registro worktrees/ del bare; nunca uses rm -rf directamente


- **Uso**:

```sh
x repo wt rm [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Id del repositorio; acepta una consulta difusa con / inicial |
| `#2` | Nombre de la rama del worktree a eliminar; debe coincidir con un worktree adjunto, de lo contrario git da error |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-h` | Mostrar la ayuda de rm |
