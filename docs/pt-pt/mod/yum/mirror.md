---
url: /pt-pt/mod/yum/mirror.md
---
# x yum mirror

Definir o espelho do yum para Debian/Ubuntu

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x yum mirror ls](#x-yum-mirror-ls) | Listar os espelhos disponíveis |
| [x yum mirror current](#x-yum-mirror-current) | Obter a URL do espelho atual |
| [x yum mirror set](#x-yum-mirror-set) | Definir o espelho, escolhendo um dos atuais e aplicando-o |
| [x yum mirror unset](#x-yum-mirror-unset) | Redefinir a fonte para a oficial original |


### x yum mirror ls

Listar os espelhos disponíveis


- **Utilização**:

```sh
x yum mirror|--xmirror ls
```

### x yum mirror current

Obter a URL do espelho atual


- **Utilização**:

```sh
x yum mirror|--xmirror current
```

### x yum mirror set

Definir o espelho, escolhendo um dos atuais e aplicando-o


- **Utilização**:

```sh
x yum mirror|--xmirror set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do espelho |


### x yum mirror unset

Redefinir a fonte para a oficial original


- **Utilização**:

```sh
x yum mirror|--xmirror unset
```