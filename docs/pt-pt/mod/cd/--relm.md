---
url: /pt-pt/mod/cd/--relm.md
---
# x cd --relm

Gestão de relm


::: tip O nome relm [ws&#124;git&#124;nm&#124;lm] já está a ser usado.
:ws   aponta para o diretório raiz atual do workspace do .x-cmd

  :git  aponta para o diretório .git atual

  :nm   aponta para o diretório .node_modules atual

  :lm   aponta para o diretório .lua_modules atual
:::


## Exemplos

Listar todos os valores de relm definidos no ambiente

```sh
c -r ls
```

Obter o diretório relm chamado git

```sh
c -r get git
```

Definir o alias de caminhos personalizados e redirecionar para o diretório correspondente

```sh
c -r set t /path/to/directory
c :t

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cd --relm ls](#x-cd-relm-ls) | Listar os relm predefinidos e personalizados |
| [x cd --relm set](#x-cd-relm-set) | Definir um diretório relm personalizado |
| [x cd --relm get](#x-cd-relm-get) | Obter o diretório relm especificado |
| [x cd --relm rm](#x-cd-relm-rm) | Eliminar o diretório relm especificado |
| [x cd --relm cd](#x-cd-relm-cd) | Ir para o diretório relm especificado |


### x cd --relm ls

Listar os relm predefinidos e personalizados


- **Utilização**:

```sh
x cd --relm|-r ls
```

### x cd --relm set

Definir um diretório relm personalizado


- **Utilização**:

```sh
x cd --relm|-r set <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do relm |
| `#2` | Caminho do diretório |


### x cd --relm get

Obter o diretório relm especificado


- **Utilização**:

```sh
x cd --relm|-r get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do relm |


### x cd --relm rm

Eliminar o diretório relm especificado


- **Utilização**:

```sh
x cd --relm|-r rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do relm |


### x cd --relm cd

Ir para o diretório relm especificado


- **Utilização**:

```sh
x cd --relm|-r cd <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do relm |
