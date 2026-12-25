---
url: /pt-pt/mod/mirror/cargo.md
---
# x mirror cargo

Configurar o espelho do cargo para o desenvolvimento Rust

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mirror cargo ls](#x-mirror-cargo-ls) | Listar as fontes de mirror disponíveis |
| [x mirror cargo current](#x-mirror-cargo-current) | Obter o URL da fonte de espelho atual |
| [x mirror cargo set](#x-mirror-cargo-set) | Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a |
| [x mirror cargo unset](#x-mirror-cargo-unset) | Repor a fonte oficial original |


### x mirror cargo ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x mirror cargo ls
```

### x mirror cargo current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x mirror cargo current
```

### x mirror cargo set

Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x mirror cargo set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x mirror cargo unset

Repor a fonte oficial original


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x mirror cargo unset ls](#x-mirror-cargo-unset-ls) | Listar as fontes de reversão disponíveis |


### x mirror cargo unset ls

Listar as fontes de reversão disponíveis


- **Utilização**:

```sh
x mirror cargo unset ls
```