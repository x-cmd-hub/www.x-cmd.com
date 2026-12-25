---
url: /pt-pt/mod/gh/package.md
---
# x gh package

gestão de GitHub Packages

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh package ls](#x-gh-package-ls) | Listar pacotes por proprietário |
| [x gh package info](#x-gh-package-info) | Mostrar informações dos pacotes |
| [x gh package rm](#x-gh-package-rm) | Remover pacotes |
| [x gh package tag](#x-gh-package-tag) | Gestão de etiquetas de pacotes |


### x gh package ls

Listar pacotes por proprietário


- **Exemplos**:

Listar os pacotes relacionados com contentores da organização Google no GitHub

```sh
x gh package ls --owner google --package_type container
```

- **Utilização**:

```sh
x gh package ls
```

### x gh package info

Mostrar informações dos pacotes


- **Exemplos**:

Mostrar informações sobre o pacote slo-generator

```sh
x gh package info --owner google --package_type container slo-generator
```

- **Utilização**:

```sh
x gh package info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do pacote |


### x gh package rm

Remover pacotes


- **Exemplos**:

Remover o pacote slo-generator

```sh
x gh package rm --yes --owner google --package_type container slo-generator
```

- **Utilização**:

```sh
x gh package rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do pacote |


### x gh package tag

Gestão de etiquetas de pacotes


- **Exemplos**:

Listar todas as etiquetas de slo-generator

```sh
x gh package tag ls --owner google --package_name slo-generator --package_type container
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gh package tag ls](#x-gh-package-tag-ls) | Listar etiquetas de pacotes por proprietário |
| [x gh package tag info](#x-gh-package-tag-info) | Obter informações sobre as etiquetas dos pacotes do proprietário |
| [x gh package tag rm](#x-gh-package-tag-rm) | Remover as etiquetas dos pacotes do proprietário |


### x gh package tag ls

Listar etiquetas de pacotes por proprietário


- **Utilização**:

```sh
x gh package tag ls
```

### x gh package tag info

Obter informações sobre as etiquetas dos pacotes do proprietário


- **Exemplos**:

Obter a etiqueta do pacote slo-generator, ID da etiqueta 179480285

```sh
x gh package tag info  --owner google --package_name slo-generator --package_type container 179480285
```

- **Utilização**:

```sh
x gh package tag info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão do pacote (obtém com `x gh package tag ls`) |


### x gh package tag rm

Remover as etiquetas dos pacotes do proprietário


- **Exemplos**:

Remover a etiqueta do pacote slo-generator, ID da etiqueta 179480285

```sh
x gh package tag rm  --owner google --package_name slo-generator --package_type container 179480285
```

- **Utilização**:

```sh
x gh package tag rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão do pacote (obtém com `x gh package tag ls`) |
