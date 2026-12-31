---
url: /pt-br/mod/gh/repo-file.md
---
# x gh repo file

gestão de colaboradores do repositório

## Exemplo

Listar o conteúdo do diretório raiz do repositório

```sh
x gh repo file ls --repo <owner/repo>
```

Listar o conteúdo do diretório &lt;dir&gt; especificado do repositório

```sh
x gh repo file ls --repo <owner/repo> <dir>
```

Fazer upload do arquivo local &lt;base_file_path&gt; para &lt;target_file_path&gt; do branch padrão do repositório github &lt;owner/repo&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh repo file ls](#x-gh-repo-file-ls) | Listar o conteúdo do diretório do repositório |
| [x gh repo file tree](#x-gh-repo-file-tree) | Listar a árvore de conteúdo do diretório do repositório |
| [x gh repo file upload](#x-gh-repo-file-upload) | Fazer upload de um arquivo para o repositório |
| [x gh repo file download](#x-gh-repo-file-download) | Baixar um arquivo do repositório |


### x gh repo file ls

Listar o conteúdo do diretório do repositório



::: tip
Se quiser listar todos os arquivos, pode usar o comando `x gh repo file tree`
:::


- **Uso**:

```sh
x gh repo file ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório do repositório. Por omissão é o caminho raiz |


### x gh repo file tree

Listar a árvore de conteúdo do diretório do repositório



::: tip
O limite do array de árvore é de 100.000 entradas com tamanho máximo de 7 MB ao usar o parâmetro recursivo.
:::


- **Uso**:

```sh
x gh repo file tree <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | SHA da árvore de destino. Por omissão é a raiz do repositório |


### x gh repo file upload

Fazer upload de um arquivo para o repositório


- **Exemplo**:

Fazer upload do arquivo local &lt;base_file_path&gt; para &lt;target_file_path&gt; do branch padrão do repositório github &lt;owner/repo&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

- **Uso**:

```sh
x gh repo file upload <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do repositório de destino do carregamento |


### x gh repo file download

Baixar um arquivo do repositório


- **Uso**:

```sh
x gh repo file download <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo de destino no repositório |
| `#2` | Baixar para o caminho de arquivo local especificado. (Opcional: diretório atual) |
