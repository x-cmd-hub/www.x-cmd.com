---
url: /pt-pt/mod/gl/snippet.md
---
# x gl snippet

Gestão de fragmentos de código

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl snippet list](#x-gl-snippet-list) | Listar todos os snippets |
| [x gl snippet add](#x-gl-snippet-add) | Criar um novo snippet |
| [x gl snippet get](#x-gl-snippet-get) | Obter um único snippet |
| [x gl snippet file](#x-gl-snippet-file) | Devolve o conteúdo em bruto do ficheiro como texto simples |
| [x gl snippet edit](#x-gl-snippet-edit) | Atualizar um snippet existente |
| [x gl snippet rm](#x-gl-snippet-rm) | Eliminar um snippet existente |
| [x gl snippet public](#x-gl-snippet-public) | Listar todos os snippets públicos |


### x gl snippet list

Listar todos os snippets


- **Utilização**:

```sh
x gl snippet list|ls
```

### x gl snippet add

Criar um novo snippet


- **Utilização**:

```sh
x gl snippet add
```

### x gl snippet get

Obter um único snippet


- **Utilização**:

```sh
x gl snippet get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do snippet a recuperar |


### x gl snippet file

Devolve o conteúdo em bruto do ficheiro como texto simples


- **Utilização**:

```sh
x gl snippet file|f <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do snippet a recuperar |


### x gl snippet edit

Atualizar um snippet existente


- **Utilização**:

```sh
x gl snippet edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do snippet a atualizar |


### x gl snippet rm

Eliminar um snippet existente


- **Utilização**:

```sh
x gl snippet rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do snippet a eliminar |


### x gl snippet public

Listar todos os snippets públicos


- **Utilização**:

```sh
x gl snippet public|p
```