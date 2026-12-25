---
url: /pt-pt/mod/gt/repo-push.md
---
# x gt repo push

gestão de regras de push do repositório

## Exemplos

Definir e ativar a regra de push que apenas permite o sufixo de e-mail '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt repo push set](#x-gt-repo-push-set) | Definir a regra de push do repositório |
| [x gt repo push info](#x-gt-repo-push-info) | Obter a informação da regra de push do repositório |


### x gt repo push set

Definir a regra de push do repositório


- **Exemplos**:

Definir e ativar a regra de push que apenas permite o sufixo de e-mail '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

- **Utilização**:

```sh
x gt repo push set [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--author_email_suffix` &lt;email_suffix&gt; | Definir o sufixo de e-mail do push |
| `--commit_message_regex` &lt;regex&gt; | Definir a expressão regular da mensagem de commit |
| `--max_file_size` &lt;size&gt; | Limitar o tamanho de um ficheiro (MB, &lt;=100MB) |
| `--restrict_push_own_commit` | Fazer push apenas dos teus próprios commits com o e-mail do proprietário |
| `--restrict_author_email_suffix` | Ativar o push apenas com o sufixo de e-mail indicado |
| `--restrict_commit_message` | Ativar a verificação da expressão regular da mensagem de commit |
| `--restrict_file_size` | Ativar a verificação do tamanho de ficheiro |
| `--except_manager` | Ativar que os administradores do repositório ignorem todas as verificações |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo push info

Obter a informação da regra de push do repositório


- **Utilização**:

```sh
x gt repo push info [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |
