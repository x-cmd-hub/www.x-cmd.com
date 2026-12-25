---
url: /pt-pt/mod/gh/repo-file.md
---
# x gh repo file

gestão de colaboradores do repositório

## Exemplos

Listar o conteúdo do diretório raiz do repositório

```sh
x gh repo file ls --repo <owner/repo>
```

Listar o conteúdo do diretório &lt;dir&gt; especificado do repositório

```sh
x gh repo file ls --repo <owner/repo> <dir>
```

Carregar o ficheiro local &lt;base_file_path&gt; para &lt;target_file_path&gt; do branch predefinido do repositório github &lt;owner/repo&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh repo file ls](#x-gh-repo-file-ls) | Listar o conteúdo do diretório do repositório |
| [x gh repo file tree](#x-gh-repo-file-tree) | Listar a árvore de conteúdo do diretório do repositório |
| [x gh repo file upload](#x-gh-repo-file-upload) | Carregar um ficheiro para o repositório |
| [x gh repo file download](#x-gh-repo-file-download) | Transferir um ficheiro do repositório |


### x gh repo file ls

Listar o conteúdo do diretório do repositório



::: tip
Se quiser listar todos os ficheiros, pode usar o comando `x gh repo file tree`
:::


- **Utilização**:

```sh
x gh repo file ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório do repositório. Por omissão é o caminho raiz |


### x gh repo file tree

Listar a árvore de conteúdo do diretório do repositório



::: tip
O limite do array de árvore é de 100.000 entradas com tamanho máximo de 7 MB ao usar o parâmetro recursivo.
:::


- **Utilização**:

```sh
x gh repo file tree <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | SHA da árvore de destino. Por omissão é a raiz do repositório |


### x gh repo file upload

Carregar um ficheiro para o repositório


- **Exemplos**:

Carregar o ficheiro local &lt;base_file_path&gt; para &lt;target_file_path&gt; do branch predefinido do repositório github &lt;owner/repo&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

- **Utilização**:

```sh
x gh repo file upload <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do repositório de destino do carregamento |


### x gh repo file download

Transferir um ficheiro do repositório


- **Utilização**:

```sh
x gh repo file download <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro de destino no repositório |
| `#2` | Transferir para o caminho de ficheiro local especificado. (Opcional: diretório atual) |
