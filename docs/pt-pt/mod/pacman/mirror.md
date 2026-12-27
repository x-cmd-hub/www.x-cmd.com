---
url: /pt-pt/mod/pacman/mirror.md
---
# x pacman mirror

Exibir ou alterar o espelho atual usado pelo pacman

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pacman mirror ls](#x-pacman-mirror-ls) | Listar as fontes de espelho disponíveis |
| [x pacman mirror current](#x-pacman-mirror-current) | Obter a URL da fonte de espelho atual |
| [x pacman mirror set](#x-pacman-mirror-set) | Definir a fonte de espelho: selecione uma das fontes atuais e depois configure-a |
| [x pacman mirror unset](#x-pacman-mirror-unset) | Restaurar a configuração de espelho |


### x pacman mirror ls

Listar as fontes de espelho disponíveis


- **Utilização**:

```sh
x pacman mirror ls
```

### x pacman mirror current

Obter a URL da fonte de espelho atual


- **Utilização**:

```sh
x pacman mirror current
```

### x pacman mirror set

Definir a fonte de espelho: selecione uma das fontes atuais e depois configure-a


- **Utilização**:

```sh
x pacman mirror set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x pacman mirror unset

Restaurar a configuração de espelho


- **Utilização**:

```sh
x pacman mirror unset
```