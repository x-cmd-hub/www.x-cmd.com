---
url: /pt-br/mod/gh/art.md
---
# x gh art

atalho para `x gh action artifact`

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh art ls](#x-gh-art-ls) | Interface interativa para mostrar artefatos por proprietário |
| [x gh art ll](#x-gh-art-ll) | Listar os artefatos de um repositório |
| [x gh art info](#x-gh-art-info) | Obter informações detalhadas dos artefatos de uma execução de fluxo de trabalho |
| [x gh art rm](#x-gh-art-rm) | Remover um artefato do repositório |
| [x gh art download](#x-gh-art-download) | Baixar um artefato dos artefatos do repositório |


### x gh art ls

Interface interativa para mostrar artefatos por proprietário


- **Exemplo**:

Tabela interativa exibindo informações do fluxo de trabalho

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Uso**:

```sh
x gh art ls
```

### x gh art ll

Listar os artefatos de um repositório


- **Exemplo**:

Tabela de terminal exibindo informações do fluxo de trabalho

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Uso**:

```sh
x gh art ll
```

### x gh art info

Obter informações detalhadas dos artefatos de uma execução de fluxo de trabalho


- **Exemplo**:

Obter os detalhes dos artefatos de build do fluxo de trabalho com ID 1587823767 no repositório x-cmd/xx

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Uso**:

```sh
x gh art info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefato (obtido com `x gh action artifact ls`) |


### x gh art rm

Remover um artefato do repositório


- **Exemplo**:

Excluir os artefatos de build do fluxo de trabalho com ID 1587823767 no repositório x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Uso**:

```sh
x gh art rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefato (obtido com `x gh action artifact ls`) |


### x gh art download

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
x gh art download|install <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do artefato (obtido com `x gh action artifact ls`) |
