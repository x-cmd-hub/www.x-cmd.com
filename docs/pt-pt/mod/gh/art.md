---
url: /pt-pt/mod/gh/art.md
---
# x gh art

atalho para `x gh action artifact`

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh art ls](#x-gh-art-ls) | Interface interativa para mostrar artefactos por proprietário |
| [x gh art ll](#x-gh-art-ll) | Listar os artefactos de um repositório |
| [x gh art info](#x-gh-art-info) | Obter informações detalhadas dos artefactos de uma execução de fluxo de trabalho |
| [x gh art rm](#x-gh-art-rm) | Remover um artefacto do repositório |
| [x gh art download](#x-gh-art-download) | Descarregar um artefacto dos artefactos do repositório |


### x gh art ls

Interface interativa para mostrar artefactos por proprietário


- **Exemplos**:

Tabela interativa que mostra informações do fluxo de trabalho

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Utilização**:

```sh
x gh art ls
```

### x gh art ll

Listar os artefactos de um repositório


- **Exemplos**:

Tabela de terminal que mostra informações do fluxo de trabalho

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Utilização**:

```sh
x gh art ll
```

### x gh art info

Obter informações detalhadas dos artefactos de uma execução de fluxo de trabalho


- **Exemplos**:

Obter os detalhes dos artefactos de build do fluxo de trabalho com ID 1587823767 no repositório x-cmd/xx

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Utilização**:

```sh
x gh art info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefacto (obtido com `x gh action artifact ls`) |


### x gh art rm

Remover um artefacto do repositório


- **Exemplos**:

Eliminar os artefactos de build do fluxo de trabalho com ID 1587823767 no repositório x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Utilização**:

```sh
x gh art rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefacto (obtido com `x gh action artifact ls`) |


### x gh art download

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
x gh art download|install <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefacto (obtido com `x gh action artifact ls`) |
