---
url: /pt-pt/mod/gh/repo-release.md
---
# x gh repo release

gestão de versões do repositório

## Exemplos

Listar todas as versões publicadas do repositório x-cmd/x-cmd

```sh
x gh repo release ls -r x-cmd/x-cmd
```

Criar uma versão para a tag v0.0.1

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Carregar o ficheiro &lt;file_path&gt; como anexo da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh repo release ls](#x-gh-repo-release-ls) | Listar as versões do repositório |
| [x gh repo release create](#x-gh-repo-release-create) | Criar uma versão do repositório |
| [x gh repo release edit](#x-gh-repo-release-edit) | Atualizar as informações da versão |
| [x gh repo release info](#x-gh-repo-release-info) | Mostrar informações detalhadas da versão |
| [x gh repo release latest](#x-gh-repo-release-latest) | Mostrar a versão mais recente |
| [x gh repo release rm](#x-gh-repo-release-rm) | Remover a versão do repositório |
| [x gh repo release attachment](#x-gh-repo-release-attachment) | Gestão de anexos da versão |


### x gh repo release ls

Listar as versões do repositório


- **Exemplos**:

Listar todas as versões publicadas do repositório x-cmd/x-cmd

```sh
x gh repo release ls -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x gh repo release ls
```

### x gh repo release create

Criar uma versão do repositório


- **Exemplos**:

Criar uma versão para a tag v0.0.1

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Criar uma versão chamada v1.1.0 com a descrição '# v1.1.0' no branch main do repositório x-cmd/x-cmd

```sh
x gh repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Utilização**:

```sh
x gh repo release create
```

### x gh repo release edit

Atualizar as informações da versão


- **Exemplos**:

Editar a versão com ID &lt;release_id&gt; como versão preliminar

```sh
x gh repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Utilização**:

```sh
x gh repo release edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release (obtém com `x gh repo release ls`) |


### x gh repo release info

Mostrar informações detalhadas da versão


- **Exemplos**:

Mostrar as informações da versão com ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x gh repo release info -r x-cmd/x-cmd <release_id>
```

- **Utilização**:

```sh
x gh repo release info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão (obtido com `x gh repo release ls`) |


### x gh repo release latest

Mostrar a versão mais recente


- **Exemplos**:

Mostrar a versão mais recente do x-cmd/x-cmd

```sh
x gh repo release latest -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x gh repo release latest
```

### x gh repo release rm

Remover a versão do repositório


- **Exemplos**:

Remover a versão com ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x gh repo release rm -r x-cmd/x-cmd <release_id>
```

- **Utilização**:

```sh
x gh repo release rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão (obtido com `x gh repo release ls`) |


### x gh repo release attachment

Gestão de anexos da versão


- **Exemplos**:

Listar todos os recursos anexos da versão com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

Enviar o ficheiro &lt;file_path&gt; como anexo da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

Descarregar todos os anexos da versão com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gh repo release attachment ls](#x-gh-repo-release-attachment-ls) | Listar os anexos da versão |
| [x gh repo release attachment info](#x-gh-repo-release-attachment-info) | Obter informações de um anexo da versão |
| [x gh repo release attachment upload](#x-gh-repo-release-attachment-upload) | Enviar um anexo da versão |
| [x gh repo release attachment edit](#x-gh-repo-release-attachment-edit) | Editar as informações do anexo da versão |
| [x gh repo release attachment rm](#x-gh-repo-release-attachment-rm) | Eliminar um anexo da versão |
| [x gh repo release attachment download](#x-gh-repo-release-attachment-download) | Descarregar os anexos especificados da versão |
| [x gh repo release attachment downloadall](#x-gh-repo-release-attachment-downloadall) | Descarregar todos os anexos da versão especificada |


### x gh repo release attachment ls

Listar os anexos da versão


- **Exemplos**:

Listar todos os recursos anexos da versão com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

- **Utilização**:

```sh
x gh repo release attachment|asset ls
```

### x gh repo release attachment info

Obter informações de um anexo da versão


- **Exemplos**:

Mostrar as informações do anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment info --repo <owner/repo> <attachment_id>
```

- **Utilização**:

```sh
x gh repo release attachment|asset info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo (obtido com `x gh repo release attachment ls`) |


### x gh repo release attachment upload

Enviar um anexo da versão


- **Exemplos**:

Enviar o ficheiro &lt;file_path&gt; como anexo da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

- **Utilização**:

```sh
x gh repo release attachment|asset upload <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do ficheiro anexo a enviar, stdin '-' |


### x gh repo release attachment edit

Editar as informações do anexo da versão


- **Exemplos**:

Mudar o nome dos anexos no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment edit --repo <owner/repo> --name <file_name> <attachment_id>
```

- **Utilização**:

```sh
x gh repo release attachment|asset edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo (obtido com `x gh repo release attachment ls`) |


### x gh repo release attachment rm

Eliminar um anexo da versão


- **Exemplos**:

Remover o anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment rm --repo <owner/repo> <attachment_id>
```

- **Utilização**:

```sh
x gh repo release attachment|asset rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo (obtido com `x gh repo release attachment ls`) |


### x gh repo release attachment download

Descarregar os anexos especificados da versão


- **Exemplos**:

Descarregar o anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment download --repo <owner/repo> <attachment_id>
```

- **Utilização**:

```sh
x gh repo release attachment|asset download <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo (obtido com `x gh repo release attachment ls`) |


### x gh repo release attachment downloadall

Descarregar todos os anexos da versão especificada


- **Exemplos**:

Descarregar todos os anexos da versão com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Utilização**:

```sh
x gh repo release attachment|asset downloadall <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |
