---
url: /pt-pt/mod/dnf/mirror.md
---
# x dnf mirror

Definir o espelho do dnf

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x dnf mirror ls](#x-dnf-mirror-ls) | Listar as fontes de mirror disponíveis |
| [x dnf mirror current](#x-dnf-mirror-current) | Obter o URL da fonte de espelho atual |
| [x dnf mirror set](#x-dnf-mirror-set) | Definir a fonte do espelho: seleciona uma das fontes atuais e aplica-a |
| [x dnf mirror unset](#x-dnf-mirror-unset) | Repor a fonte oficial original |


### x dnf mirror ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x dnf mirror ls
```

### x dnf mirror current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x dnf mirror current
```

### x dnf mirror set

Definir a fonte do espelho: seleciona uma das fontes atuais e aplica-a


- **Utilização**:

```sh
x dnf mirror set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte do mirror |


### x dnf mirror unset

Repor a fonte oficial original


- **Utilização**:

```sh
x dnf mirror unset
```