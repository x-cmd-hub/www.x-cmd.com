---
url: /pt-br/mod/gt/repo-release.md
---
# x gt repo release

gestão de versões do repositório

## Exemplo

Listar todas as versões publicadas do repositório x-cmd/x-cmd

```sh
x gt repo release ls -r x-cmd/x-cmd
```

Criar no x-cmd/x-cmd a versão v1.1.0 com a descrição '# v1.1.0' no ramo main

```sh
x gt repo release create --repo x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

Fazer upload de um arquivo como anexo de uma versão do repositório x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

Listar todos os anexos de uma versão do repositório x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gt repo release ls](#x-gt-repo-release-ls) | Listar as versões do repositório |
| [x gt repo release create](#x-gt-repo-release-create) | Criar uma versão do repositório |
| [x gt repo release info](#x-gt-repo-release-info) | Mostrar informações detalhadas do repositório |
| [x gt repo release edit](#x-gt-repo-release-edit) | Atualizar as informações da versão |
| [x gt repo release rm](#x-gt-repo-release-rm) | Remover a versão do repositório |
| [x gt repo release latest](#x-gt-repo-release-latest) | Mostrar a versão mais recente |
| [x gt repo release attachment](#x-gt-repo-release-attachment) | Gerenciamento de anexos de versões do repositório |


### x gt repo release ls

Listar as versões do repositório


- **Exemplo**:

Listar todas as versões publicadas do repositório x-cmd/x-cmd

```sh
x gt repo release ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x gt repo release ls
```

### x gt repo release create

Criar uma versão do repositório


- **Exemplo**:

Criar uma versão chamada v1.1.0 com a descrição '# v1.1.0' no branch main do repositório x-cmd/x-cmd

```sh
x gt repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Uso**:

```sh
x gt repo release create
```

### x gt repo release info

Mostrar informações detalhadas do repositório


- **Exemplo**:

Mostrar as informações da versão com o ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x gt repo release info -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x gt repo release info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão (obtenha com `x gt repo release ls`) |


### x gt repo release edit

Atualizar as informações da versão


- **Exemplo**:

Editar a versão com o ID &lt;release_id&gt; como versão preliminar

```sh
x gt repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Uso**:

```sh
x gt repo release edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão (obtenha com `x gt repo release ls`) |


### x gt repo release rm

Remover a versão do repositório


- **Exemplo**:

Remover a versão com o ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x gt repo release rm -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x gt repo release rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão (obtenha com `x gt repo release ls`) |


### x gt repo release latest

Mostrar a versão mais recente


- **Exemplo**:

Mostrar a versão mais recente do x-cmd/x-cmd

```sh
x gt repo release latest -r x-cmd/x-cmd
```

- **Uso**:

```sh
x gt repo release latest
```

### x gt repo release attachment

Gerenciamento de anexos de versões do repositório


- **Exemplo**:

Enviar &lt;file_path&gt; como anexo à versão &lt;release_id&gt; do repositório x-cmd/x-cmd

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

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt repo release attachment ls](#x-gt-repo-release-attachment-ls) | Listar os anexos das versões |
| [x gt repo release attachment info](#x-gt-repo-release-attachment-info) | Obter informações do anexo da versão |
| [x gt repo release attachment upload](#x-gt-repo-release-attachment-upload) | Enviar um arquivo como anexo da versão |
| [x gt repo release attachment download](#x-gt-repo-release-attachment-download) | Baixar o anexo da versão |
| [x gt repo release attachment rm](#x-gt-repo-release-attachment-rm) | Remover o anexo da versão |


### x gt repo release attachment ls

Listar os anexos das versões


- **Exemplo**:

Listar todos os anexos da versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Exibir a lista de anexos da versão &lt;release_id&gt; como JSON bruto

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id> --json
```

- **Uso**:

```sh
x gt repo release attachment|asset ls
```

### x gt repo release attachment info

Obter informações do anexo da versão


- **Exemplo**:

Mostrar as informações do anexo &lt;attachment_id&gt; na versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment info --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

- **Uso**:

```sh
x gt repo release attachment|asset info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo da versão (obtenha com `x gt repo release attachment ls`) |


### x gt repo release attachment upload

Enviar um arquivo como anexo da versão



::: tip
Leia o arquivo da stdin passando `-` como &lt;file_path&gt;. O nome do anexo assume por padrão o nome de arquivo do argumento de caminho.
:::


- **Exemplo**:

Enviar &lt;file_path&gt; como anexo à versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

- **Uso**:

```sh
x gt repo release attachment|asset upload <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo de anexo a enviar. Use `-` para ler da stdin |


### x gt repo release attachment download

Baixar o anexo da versão


- **Exemplo**:

Baixar o anexo &lt;attachment_id&gt; da versão &lt;release_id&gt; do repositório x-cmd/x-cmd para o diretório atual

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

Baixar o anexo &lt;attachment_id&gt; da versão &lt;release_id&gt; do repositório x-cmd/x-cmd para o diretório ./dist

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> --dir ./dist <attachment_id>
```

- **Uso**:

```sh
x gt repo release attachment|asset download <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo da versão (obtenha com `x gt repo release attachment ls`) |


### x gt repo release attachment rm

Remover o anexo da versão


- **Exemplo**:

Remover o anexo &lt;attachment_id&gt; da versão &lt;release_id&gt; do repositório x-cmd/x-cmd

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Uso**:

```sh
x gt repo release attachment|asset rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo da versão (obtenha com `x gt repo release attachment ls`) |
