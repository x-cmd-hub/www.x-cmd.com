---
url: /pt-br/mod/mirror/dnf.md
---
# x mirror dnf

Configurar o espelho do dnf para dnf

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror dnf ls](#x-mirror-dnf-ls) | Listar as fontes de espelho disponíveis |
| [x mirror dnf current](#x-mirror-dnf-current) | Obter a URL da fonte de espelho atual |
| [x mirror dnf set](#x-mirror-dnf-set) | Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a |
| [x mirror dnf unset](#x-mirror-dnf-unset) | Redefinir a fonte para a oficial original |


### x mirror dnf ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x mirror dnf ls
```

### x mirror dnf current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x mirror dnf current
```

### x mirror dnf set

Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a


- **Uso**:

```sh
x mirror dnf set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x mirror dnf unset

Redefinir a fonte para a oficial original


- **Uso**:

```sh
x mirror dnf unset
```