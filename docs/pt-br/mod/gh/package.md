---
url: /pt-br/mod/gh/package.md
---
# x gh package

gerenciamento de GitHub Packages

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh package ls](#x-gh-package-ls) | Listar pacotes por proprietário |
| [x gh package info](#x-gh-package-info) | Exibir informações dos pacotes |
| [x gh package rm](#x-gh-package-rm) | Remover pacotes |
| [x gh package tag](#x-gh-package-tag) | Gerenciamento de etiquetas de pacotes |


### x gh package ls

Listar pacotes por proprietário


- **Exemplo**:

Listar os pacotes relacionados a contêineres da organização do Google no GitHub

```sh
x gh package ls --owner google --package_type container
```

- **Uso**:

```sh
x gh package ls
```

### x gh package info

Exibir informações dos pacotes


- **Exemplo**:

Exibir informações sobre o pacote slo-generator

```sh
x gh package info --owner google --package_type container slo-generator
```

- **Uso**:

```sh
x gh package info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do pacote |


### x gh package rm

Remover pacotes


- **Exemplo**:

Remover o pacote slo-generator

```sh
x gh package rm --yes --owner google --package_type container slo-generator
```

- **Uso**:

```sh
x gh package rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do pacote |


### x gh package tag

Gerenciamento de etiquetas de pacotes


- **Exemplo**:

Listar todas as etiquetas de slo-generator

```sh
x gh package tag ls --owner google --package_name slo-generator --package_type container
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gh package tag ls](#x-gh-package-tag-ls) | Listar etiquetas de pacotes por proprietário |
| [x gh package tag info](#x-gh-package-tag-info) | Obter informações sobre as etiquetas dos pacotes do proprietário |
| [x gh package tag rm](#x-gh-package-tag-rm) | Remover as etiquetas dos pacotes do proprietário |


### x gh package tag ls

Listar etiquetas de pacotes por proprietário


- **Uso**:

```sh
x gh package tag ls
```

### x gh package tag info

Obter informações sobre as etiquetas dos pacotes do proprietário


- **Exemplo**:

Obter a etiqueta do pacote slo-generator, ID da etiqueta 179480285

```sh
x gh package tag info  --owner google --package_name slo-generator --package_type container 179480285
```

- **Uso**:

```sh
x gh package tag info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão do pacote (obtenha com `x gh package tag ls`) |


### x gh package tag rm

Remover as etiquetas dos pacotes do proprietário


- **Exemplo**:

Remover a etiqueta do pacote slo-generator, ID da etiqueta 179480285

```sh
x gh package tag rm  --owner google --package_name slo-generator --package_type container 179480285
```

- **Uso**:

```sh
x gh package tag rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão do pacote (obtenha com `x gh package tag ls`) |
