---
url: /pt-br/mod/dnf/mirror.md
---
# x dnf mirror

Definir o espelho do dnf

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x dnf mirror ls](#x-dnf-mirror-ls) | Listar as fontes de espelho disponíveis |
| [x dnf mirror current](#x-dnf-mirror-current) | Obter a URL da fonte de espelho atual |
| [x dnf mirror set](#x-dnf-mirror-set) | Definir a fonte do espelho: selecione uma das fontes atuais e aplique-a |
| [x dnf mirror unset](#x-dnf-mirror-unset) | Redefinir a fonte para a fonte oficial original |


### x dnf mirror ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x dnf mirror ls
```

### x dnf mirror current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x dnf mirror current
```

### x dnf mirror set

Definir a fonte do espelho: selecione uma das fontes atuais e aplique-a


- **Uso**:

```sh
x dnf mirror set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte do espelho |


### x dnf mirror unset

Redefinir a fonte para a fonte oficial original


- **Uso**:

```sh
x dnf mirror unset
```