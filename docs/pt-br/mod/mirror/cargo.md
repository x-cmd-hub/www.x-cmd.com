---
url: /pt-br/mod/mirror/cargo.md
---
# x mirror cargo

Configurar o espelho do cargo para o desenvolvimento Rust

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror cargo ls](#x-mirror-cargo-ls) | Listar as fontes de espelho disponíveis |
| [x mirror cargo current](#x-mirror-cargo-current) | Obter a URL da fonte de espelho atual |
| [x mirror cargo set](#x-mirror-cargo-set) | Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a |
| [x mirror cargo unset](#x-mirror-cargo-unset) | Redefinir a fonte para a oficial original |


### x mirror cargo ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x mirror cargo ls
```

### x mirror cargo current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x mirror cargo current
```

### x mirror cargo set

Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a


- **Uso**:

```sh
x mirror cargo set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x mirror cargo unset

Redefinir a fonte para a oficial original


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x mirror cargo unset ls](#x-mirror-cargo-unset-ls) | Listar as fontes de reversão disponíveis |


### x mirror cargo unset ls

Listar as fontes de reversão disponíveis


- **Uso**:

```sh
x mirror cargo unset ls
```