---
url: /pt-br/mod/gh/repo-release.md
---
# x gh repo release

gestão de versões do repositório

## Exemplo

Listar todas as versões publicadas do repositório x-cmd/x-cmd

```sh
x gh repo release ls -r x-cmd/x-cmd
```

Criar uma versão para a tag v0.0.1

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Fazer upload do arquivo &lt;file_path&gt; como anexo da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh repo release ls](#x-gh-repo-release-ls) | Listar as versões do repositório |
| [x gh repo release create](#x-gh-repo-release-create) | Criar uma versão do repositório |
| [x gh repo release edit](#x-gh-repo-release-edit) | Atualizar as informações da versão |
| [x gh repo release info](#x-gh-repo-release-info) | Mostrar informações detalhadas da versão |
| [x gh repo release latest](#x-gh-repo-release-latest) | Mostrar a versão mais recente |
| [x gh repo release rm](#x-gh-repo-release-rm) | Remover a versão do repositório |
| [x gh repo release attachment](#x-gh-repo-release-attachment) | Gerenciamento de anexos da versão |


### x gh repo release ls

Listar as versões do repositório


- **Exemplo**:

Listar todas as versões publicadas do repositório x-cmd/x-cmd

```sh
x gh repo release ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x gh repo release ls
```

### x gh repo release create

Criar uma versão do repositório


- **Exemplo**:

Criar uma versão para a tag v0.0.1

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Criar uma versão chamada v1.1.0 com a descrição '# v1.1.0' no branch main do repositório x-cmd/x-cmd

```sh
x gh repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Uso**:

```sh
x gh repo release create
```

### x gh repo release edit

Atualizar as informações da versão


- **Exemplo**:

Editar a versão com ID &lt;release_id&gt; como versão preliminar

```sh
x gh repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Uso**:

```sh
x gh repo release edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release (obtenha com `x gh repo release ls`) |


### x gh repo release info

Mostrar informações detalhadas da versão


- **Exemplo**:

Mostrar as informações da versão com ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x gh repo release info -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x gh repo release info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão (obtido com `x gh repo release ls`) |


### x gh repo release latest

Mostrar a versão mais recente


- **Exemplo**:

Mostrar a versão mais recente do x-cmd/x-cmd

```sh
x gh repo release latest -r x-cmd/x-cmd
```

- **Uso**:

```sh
x gh repo release latest
```

### x gh repo release rm

Remover a versão do repositório


- **Exemplo**:

Remover a versão com ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x gh repo release rm -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x gh repo release rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão (obtido com `x gh repo release ls`) |


### x gh repo release attachment

Gerenciamento de anexos da versão


- **Exemplo**:

Listar todos os recursos anexos da versão com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

Enviar o arquivo &lt;file_path&gt; como anexo da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

Baixar todos os anexos da versão com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gh repo release attachment ls](#x-gh-repo-release-attachment-ls) | Listar os anexos da versão |
| [x gh repo release attachment info](#x-gh-repo-release-attachment-info) | Obter informações de um anexo da versão |
| [x gh repo release attachment upload](#x-gh-repo-release-attachment-upload) | Enviar um anexo da versão |
| [x gh repo release attachment edit](#x-gh-repo-release-attachment-edit) | Editar as informações do anexo da versão |
| [x gh repo release attachment rm](#x-gh-repo-release-attachment-rm) | Excluir um anexo da versão |
| [x gh repo release attachment download](#x-gh-repo-release-attachment-download) | Baixar os anexos especificados da versão |
| [x gh repo release attachment downloadall](#x-gh-repo-release-attachment-downloadall) | Baixar todos os anexos da versão especificada |


### x gh repo release attachment ls

Listar os anexos da versão


- **Exemplo**:

Listar todos os recursos anexos da versão com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset ls
```

### x gh repo release attachment info

Obter informações de um anexo da versão


- **Exemplo**:

Mostrar as informações do anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment info --repo <owner/repo> <attachment_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo (obtido com `x gh repo release attachment ls`) |


### x gh repo release attachment upload

Enviar um anexo da versão


- **Exemplo**:

Enviar o arquivo &lt;file_path&gt; como anexo da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

- **Uso**:

```sh
x gh repo release attachment|asset upload <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do arquivo anexo a ser enviado, stdin '-' |


### x gh repo release attachment edit

Editar as informações do anexo da versão


- **Exemplo**:

Renomear os anexos no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment edit --repo <owner/repo> --name <file_name> <attachment_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo (obtido com `x gh repo release attachment ls`) |


### x gh repo release attachment rm

Excluir um anexo da versão


- **Exemplo**:

Remover o anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment rm --repo <owner/repo> <attachment_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo (obtido com `x gh repo release attachment ls`) |


### x gh repo release attachment download

Baixar os anexos especificados da versão


- **Exemplo**:

Baixar o anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment download --repo <owner/repo> <attachment_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset download <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo (obtido com `x gh repo release attachment ls`) |


### x gh repo release attachment downloadall

Baixar todos os anexos da versão especificada


- **Exemplo**:

Baixar todos os anexos da versão com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset downloadall <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |
