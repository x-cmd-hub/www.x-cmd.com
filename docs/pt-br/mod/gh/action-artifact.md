---
url: /pt-br/mod/gh/action-artifact.md
---
# x gh action artifact

Gerenciamento de artefatos

## Exemplo

Listar os artefatos de um repositório

```sh
x gh action artifact ls --repo <owner/repo>
```

Baixar o artefato &lt;artifact_id&gt; dos artefatos do repositório &lt;owner/repo&gt; para o caminho local padrão

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

Baixar o artefato &lt;artifact_id&gt; dos artefatos do repositório &lt;owner/repo&gt; para o caminho local atual

```sh
x gh action artifact download --repo <owner/repo> --output . <artifact_id>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh action artifact ls](#x-gh-action-artifact-ls) | Interface interativa para mostrar artefatos por proprietário |
| [x gh action artifact ll](#x-gh-action-artifact-ll) | Listar os artefatos de um repositório |
| [x gh action artifact info](#x-gh-action-artifact-info) | Obter informações detalhadas dos artefatos de uma execução de fluxo de trabalho |
| [x gh action artifact rm](#x-gh-action-artifact-rm) | Remover um artefato do repositório |
| [x gh action artifact download](#x-gh-action-artifact-download) | Baixar um artefato dos artefatos do repositório |


### x gh action artifact ls

Interface interativa para mostrar artefatos por proprietário


- **Exemplo**:

Tabela interativa exibindo informações do fluxo de trabalho

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Uso**:

```sh
x gh action artifact ls
```

### x gh action artifact ll

Listar os artefatos de um repositório


- **Exemplo**:

Tabela de terminal exibindo informações do fluxo de trabalho

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Uso**:

```sh
x gh action artifact ll
```

### x gh action artifact info

Obter informações detalhadas dos artefatos de uma execução de fluxo de trabalho


- **Exemplo**:

Obter os detalhes dos artefatos de build do fluxo de trabalho com ID 1587823767 no repositório x-cmd/xx

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Uso**:

```sh
x gh action artifact info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefato (obtido com `x gh action artifact ls`) |


### x gh action artifact rm

Remover um artefato do repositório


- **Exemplo**:

Excluir os artefatos de build do fluxo de trabalho com ID 1587823767 no repositório x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Uso**:

```sh
x gh action artifact rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefato (obtido com `x gh action artifact ls`) |


### x gh action artifact download

Baixar um artefato dos artefatos do repositório


- **Exemplo**:

Baixar os artefatos de build da execução de fluxo de trabalho 1587823767 do repositório x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

Baixar os artefatos de build do fluxo de trabalho com ID 1587823767 do repositório `x-cmd/xx` para o diretório atual

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **Uso**:

```sh
x gh action artifact download|install <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefato (obtido com `x gh action artifact ls`) |
