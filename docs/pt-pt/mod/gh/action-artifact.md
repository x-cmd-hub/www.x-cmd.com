---
url: /pt-pt/mod/gh/action-artifact.md
---
# x gh action artifact

Gestão de artefactos

## Exemplos

Listar os artefactos de um repositório

```sh
x gh action artifact ls --repo <owner/repo>
```

Descarregar o artefacto &lt;artifact_id&gt; dos artefactos do repositório &lt;owner/repo&gt; para o caminho local predefinido

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

Descarregar o artefacto &lt;artifact_id&gt; dos artefactos do repositório &lt;owner/repo&gt; para o caminho local atual

```sh
x gh action artifact download --repo <owner/repo> --output . <artifact_id>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh action artifact ls](#x-gh-action-artifact-ls) | Interface interativa para mostrar artefactos por proprietário |
| [x gh action artifact ll](#x-gh-action-artifact-ll) | Listar os artefactos de um repositório |
| [x gh action artifact info](#x-gh-action-artifact-info) | Obter informações detalhadas dos artefactos de uma execução de fluxo de trabalho |
| [x gh action artifact rm](#x-gh-action-artifact-rm) | Remover um artefacto do repositório |
| [x gh action artifact download](#x-gh-action-artifact-download) | Descarregar um artefacto dos artefactos do repositório |


### x gh action artifact ls

Interface interativa para mostrar artefactos por proprietário


- **Exemplos**:

Tabela interativa que mostra informações do fluxo de trabalho

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Utilização**:

```sh
x gh action artifact ls
```

### x gh action artifact ll

Listar os artefactos de um repositório


- **Exemplos**:

Tabela de terminal que mostra informações do fluxo de trabalho

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Utilização**:

```sh
x gh action artifact ll
```

### x gh action artifact info

Obter informações detalhadas dos artefactos de uma execução de fluxo de trabalho


- **Exemplos**:

Obter os detalhes dos artefactos de build do fluxo de trabalho com ID 1587823767 no repositório x-cmd/xx

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Utilização**:

```sh
x gh action artifact info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefacto (obtido com `x gh action artifact ls`) |


### x gh action artifact rm

Remover um artefacto do repositório


- **Exemplos**:

Eliminar os artefactos de build do fluxo de trabalho com ID 1587823767 no repositório x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Utilização**:

```sh
x gh action artifact rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefacto (obtido com `x gh action artifact ls`) |


### x gh action artifact download

Descarregar um artefacto dos artefactos do repositório


- **Exemplos**:

Descarregar os artefactos de build da execução de fluxo de trabalho 1587823767 do repositório x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

Descarregar os artefactos de build do fluxo de trabalho com ID 1587823767 do repositório `x-cmd/xx` para o diretório atual

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **Utilização**:

```sh
x gh action artifact download|install <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefacto (obtido com `x gh action artifact ls`) |
