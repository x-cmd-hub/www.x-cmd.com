---
url: /pt-pt/mod/gl/repo-release.md
---
# x gl repo release

Gestão de versões do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl repo release ls](#x-gl-repo-release-ls) | Listar as versões do repositório |
| [x gl repo release create](#x-gl-repo-release-create) | Criar uma versão do repositório |
| [x gl repo release info](#x-gl-repo-release-info) | Mostrar informações detalhadas do repositório |
| [x gl repo release edit](#x-gl-repo-release-edit) | Editar as informações da versão |
| [x gl repo release rm](#x-gl-repo-release-rm) | Remover a versão do repositório |
| [x gl repo release attachment](#x-gl-repo-release-attachment) | Gestão de anexos da versão |


### x gl repo release ls

Listar as versões do repositório


- **Utilização**:

```sh
x gl repo release ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo release create

Criar uma versão do repositório


- **Exemplos**:

A tag a partir da qual a versão &lt;owner/repo&gt; v1.0.0 é criada

```sh
x gl repo release create --repo <owner/repo> v1.0.0
```

- **Utilização**:

```sh
x gl repo release create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A tag a partir da qual a versão é criada |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--ref` | Pode ser um SHA de commit, outro nome de tag ou um nome de branch |
| `--name` &lt;relese_name&gt; | O nome da versão (por defeito, tag_name) |
| `--description` &lt;relese_desc(support markdown)&gt; | A descrição da versão |
| `--milestones` &lt;str&gt; | O título de cada marco ao qual a versão está associada |
| `--assets_links` &lt;JSON str (stdin -)&gt; | Um objeto json de ligações de recursos predefinidos. |
| `--released_at` &lt;ISO 8601&gt; | A data em que a versão está/esteve pronta (por defeito, a hora atual) |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo release info

Mostrar informações detalhadas do repositório


- **Utilização**:

```sh
x gl repo release info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A tag Git à qual a versão está associada |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--include_html_description` | Se verdadeiro, a resposta inclui o Markdown da descrição da versão convertido em HTML |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo release edit

Editar as informações da versão


- **Utilização**:

```sh
x gl repo release edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A tag Git à qual a versão está associada |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--name` | O nome da versão |
| `--description` | A descrição da versão. Podes usar Markdown |
| `--milestones` | O título de cada marco a ser associado à versão |
| `--released_at` | A data em que a versão está/esteve pronta |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo release rm

Remover a versão do repositório


- **Utilização**:

```sh
x gl repo release rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A tag Git à qual a versão está associada |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignorar a confirmação de remoção |


### x gl repo release attachment

Gestão de anexos da versão


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gl repo release attachment ls](#x-gl-repo-release-attachment-ls) | Listar as ligações de anexos da versão do repositório |
| [x gl repo release attachment info](#x-gl-repo-release-attachment-info) | Mostrar informações detalhadas do anexo da versão |
| [x gl repo release attachment create](#x-gl-repo-release-attachment-create) | Criar uma ligação de versão do repositório |
| [x gl repo release attachment edit](#x-gl-repo-release-attachment-edit) | Editar as informações da ligação do anexo da versão do repositório |
| [x gl repo release attachment rm](#x-gl-repo-release-attachment-rm) | Remover a ligação do anexo da versão do repositório |
| [x gl repo release attachment upload](#x-gl-repo-release-attachment-upload) | Enviar um ficheiro como recurso e criar a ligação de recurso da versão |


### x gl repo release attachment ls

Listar as ligações de anexos da versão do repositório


- **Utilização**:

```sh
x gl repo release attachment|asset ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--tag_name` | A tag Git à qual a versão está associada |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo release attachment info

Mostrar informações detalhadas do anexo da versão


- **Utilização**:

```sh
x gl repo release attachment|asset info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da ligação |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--tag_name` | A tag Git à qual a versão está associada |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo release attachment create

Criar uma ligação de versão do repositório


- **Utilização**:

```sh
x gl repo release attachment|asset create [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--tag_name` | A tag Git à qual a versão está associada |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--name` | O nome da ligação. Os nomes de ligação devem ser únicos na versão |
| `--url` | O URL da ligação |
| `--filepath` | Caminho opcional para uma ligação direta de recurso |
| `--link_type` | O tipo da ligação |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo release attachment edit

Editar as informações da ligação do anexo da versão do repositório


- **Utilização**:

```sh
x gl repo release attachment|asset edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da ligação |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--tag_name` | A tag Git à qual a versão está associada |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--name` | O nome da ligação. Os nomes de ligação devem ser únicos na versão |
| `--url` | O URL da ligação |
| `--filepath` | Caminho opcional para uma ligação direta de recurso |
| `--link_type` | O tipo da ligação |
| `--json`, `-j` | Mostrar dados JSON em bruto |


### x gl repo release attachment rm

Remover a ligação do anexo da versão do repositório


- **Utilização**:

```sh
x gl repo release attachment|asset rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da ligação |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--tag_name` | A tag Git à qual a versão está associada |
| `--yes`, `-y` | Ignorar a confirmação de remoção |


### x gl repo release attachment upload

Enviar um ficheiro como recurso e criar a ligação de recurso da versão


- **Exemplos**:

Enviar o ficheiro &lt;file_path&gt; como anexo da tag de versão &lt;tag&gt; do repositório &lt;owner/repo&gt;

```sh
x gl repo release attachment upload --repo|-r <owner/repo> --tag_name <tag> <file_path>
```

- **Utilização**:

```sh
x gl repo release attachment|asset upload [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de destino do ficheiro anexo a enviar (stdin -) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--tag_name` &lt;tag&gt; | A tag Git à qual a versão está associada |
| `--name` &lt;link_name&gt; | O nome da ligação do anexo (por defeito, o nome do ficheiro) |
| `--filepath` &lt;path&gt; | Caminho opcional para uma ligação direta de recurso. (por defeito: /filename) |
| `--link_type` &lt;type&gt; | O tipo da ligação |
