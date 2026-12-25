---
url: /pt-pt/mod/gt/repo-release.md
---
# x gt repo release

gestão de versões do repositório

## Exemplos

Listar todas as versões publicadas do repositório x-cmd/x-cmd

```sh
x gt repo release ls -r x-cmd/x-cmd
```

Criar no x-cmd/x-cmd a versão v1.1.0 com a descrição '# v1.1.0' no ramo main

```sh
x gt repo release create --repo x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

Carregar um ficheiro como anexo de uma versão do repositório x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

Listar todos os anexos de uma versão do repositório x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt repo release ls](#x-gt-repo-release-ls) | Listar as versões do repositório |
| [x gt repo release create](#x-gt-repo-release-create) | Criar uma versão do repositório |
| [x gt repo release info](#x-gt-repo-release-info) | Mostrar informações detalhadas do repositório |
| [x gt repo release edit](#x-gt-repo-release-edit) | Atualizar as informações da versão |
| [x gt repo release rm](#x-gt-repo-release-rm) | Remover a versão do repositório |
| [x gt repo release latest](#x-gt-repo-release-latest) | Mostrar a versão mais recente |
| [x gt repo release attachment](#x-gt-repo-release-attachment) | Gestão de anexos de versões do repositório |


### x gt repo release ls

Listar as versões do repositório


- **Exemplos**:

Listar todas as versões publicadas do repositório x-cmd/x-cmd

```sh
x gt repo release ls -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x gt repo release ls
```

### x gt repo release create

Criar uma versão do repositório


- **Exemplos**:

Criar uma versão chamada v1.1.0 com a descrição '# v1.1.0' no branch main do repositório x-cmd/x-cmd

```sh
x gt repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Utilização**:

```sh
x gt repo release create
```

### x gt repo release info

Mostrar informações detalhadas do repositório


- **Exemplos**:

Mostrar as informações da versão com o ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x gt repo release info -r x-cmd/x-cmd <release_id>
```

- **Utilização**:

```sh
x gt repo release info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão (obtém-se com `x gt repo release ls`) |


### x gt repo release edit

Atualizar as informações da versão


- **Exemplos**:

Editar a versão com o ID &lt;release_id&gt; como versão preliminar

```sh
x gt repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Utilização**:

```sh
x gt repo release edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão (obtém-se com `x gt repo release ls`) |


### x gt repo release rm

Remover a versão do repositório


- **Exemplos**:

Remover a versão com o ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x gt repo release rm -r x-cmd/x-cmd <release_id>
```

- **Utilização**:

```sh
x gt repo release rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão (obtém-se com `x gt repo release ls`) |


### x gt repo release latest

Mostrar a versão mais recente


- **Exemplos**:

Mostrar a versão mais recente do x-cmd/x-cmd

```sh
x gt repo release latest -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x gt repo release latest
```

### x gt repo release attachment

Gestão de anexos de versões do repositório


- **Exemplos**:

Carregar &lt;file_path&gt; como anexo na versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

Listar todos os anexos da versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Remover o anexo &lt;attachment_id&gt; da versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt repo release attachment ls](#x-gt-repo-release-attachment-ls) | Listar os anexos das versões |
| [x gt repo release attachment info](#x-gt-repo-release-attachment-info) | Obter informações do anexo da versão |
| [x gt repo release attachment upload](#x-gt-repo-release-attachment-upload) | Carregar um ficheiro como anexo da versão |
| [x gt repo release attachment download](#x-gt-repo-release-attachment-download) | Descarregar o anexo da versão |
| [x gt repo release attachment rm](#x-gt-repo-release-attachment-rm) | Remover o anexo da versão |


### x gt repo release attachment ls

Listar os anexos das versões


- **Exemplos**:

Listar todos os anexos da versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Apresentar a lista de anexos da versão &lt;release_id&gt; como JSON em bruto

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id> --json
```

- **Utilização**:

```sh
x gt repo release attachment|asset ls
```

### x gt repo release attachment info

Obter informações do anexo da versão


- **Exemplos**:

Mostrar as informações do anexo &lt;attachment_id&gt; na versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment info --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

- **Utilização**:

```sh
x gt repo release attachment|asset info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo da versão (obtém-se com `x gt repo release attachment ls`) |


### x gt repo release attachment upload

Carregar um ficheiro como anexo da versão



::: tip
Lê o ficheiro da stdin passando `-` como &lt;file_path&gt;. O nome do anexo assume por predefinição o nome de ficheiro do argumento de caminho.
:::


- **Exemplos**:

Carregar &lt;file_path&gt; como anexo na versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

- **Utilização**:

```sh
x gt repo release attachment|asset upload <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro anexo a carregar. Usa `-` para ler da stdin |


### x gt repo release attachment download

Descarregar o anexo da versão


- **Exemplos**:

Descarregar o anexo &lt;attachment_id&gt; da versão &lt;release_id&gt; do repositório x-cmd/x-cmd para o diretório atual

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

Descarregar o anexo &lt;attachment_id&gt; da versão &lt;release_id&gt; do repositório x-cmd/x-cmd para o diretório ./dist

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> --dir ./dist <attachment_id>
```

- **Utilização**:

```sh
x gt repo release attachment|asset download <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo da versão (obtém-se com `x gt repo release attachment ls`) |


### x gt repo release attachment rm

Remover o anexo da versão


- **Exemplos**:

Remover o anexo &lt;attachment_id&gt; da versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Utilização**:

```sh
x gt repo release attachment|asset rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo da versão (obtém-se com `x gt repo release attachment ls`) |
