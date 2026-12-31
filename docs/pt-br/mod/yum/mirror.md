---
url: /pt-br/mod/yum/mirror.md
---
# x yum mirror

Definir o espelho do yum para Debian/Ubuntu

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x yum mirror ls](#x-yum-mirror-ls) | Listar os espelhos disponíveis |
| [x yum mirror current](#x-yum-mirror-current) | Obter a URL do espelho atual |
| [x yum mirror set](#x-yum-mirror-set) | Definir o espelho, escolhendo um dos atuais e aplicando-o |
| [x yum mirror unset](#x-yum-mirror-unset) | Redefinir a fonte para a oficial original |


### x yum mirror ls

Listar os espelhos disponíveis


- **Uso**:

```sh
x yum mirror|--xmirror ls
```

### x yum mirror current

Obter a URL do espelho atual


- **Uso**:

```sh
x yum mirror|--xmirror current
```

### x yum mirror set

Definir o espelho, escolhendo um dos atuais e aplicando-o


- **Uso**:

```sh
x yum mirror|--xmirror set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do espelho |


### x yum mirror unset

Redefinir a fonte para a oficial original


- **Uso**:

```sh
x yum mirror|--xmirror unset
```