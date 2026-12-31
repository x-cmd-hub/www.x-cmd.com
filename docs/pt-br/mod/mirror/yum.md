---
url: /pt-br/mod/mirror/yum.md
---
# x mirror yum

Configurar o espelho do yum para centos/redhat

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror yum ls](#x-mirror-yum-ls) | Listar as fontes de espelho disponíveis |
| [x mirror yum current](#x-mirror-yum-current) | Obter a URL da fonte de espelho atual |
| [x mirror yum set](#x-mirror-yum-set) | Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a |
| [x mirror yum unset](#x-mirror-yum-unset) | Redefinir a fonte para a oficial original |


### x mirror yum ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x mirror yum ls
```

### x mirror yum current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x mirror yum current
```

### x mirror yum set

Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a


- **Uso**:

```sh
x mirror yum set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x mirror yum unset

Redefinir a fonte para a oficial original


- **Uso**:

```sh
x mirror yum unset
```