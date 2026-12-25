---
url: /pt-pt/mod/mirror/yum.md
---
# x mirror yum

Configurar o espelho do yum para centos/redhat

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mirror yum ls](#x-mirror-yum-ls) | Listar as fontes de mirror disponíveis |
| [x mirror yum current](#x-mirror-yum-current) | Obter o URL da fonte de espelho atual |
| [x mirror yum set](#x-mirror-yum-set) | Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a |
| [x mirror yum unset](#x-mirror-yum-unset) | Repor a fonte oficial original |


### x mirror yum ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x mirror yum ls
```

### x mirror yum current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x mirror yum current
```

### x mirror yum set

Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x mirror yum set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x mirror yum unset

Repor a fonte oficial original


- **Utilização**:

```sh
x mirror yum unset
```