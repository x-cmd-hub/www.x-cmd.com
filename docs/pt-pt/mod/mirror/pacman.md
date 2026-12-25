---
url: /pt-pt/mod/mirror/pacman.md
---
# x mirror pacman

Configurar o espelho do pacman para pacman

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mirror pacman ls](#x-mirror-pacman-ls) | Listar as fontes de mirror disponíveis |
| [x mirror pacman current](#x-mirror-pacman-current) | Obter o URL da fonte de espelho atual |
| [x mirror pacman set](#x-mirror-pacman-set) | Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a |
| [x mirror pacman unset](#x-mirror-pacman-unset) | A restaurar a configuração do espelho |


### x mirror pacman ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x mirror pacman ls
```

### x mirror pacman current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x mirror pacman current
```

### x mirror pacman set

Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x mirror pacman set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x mirror pacman unset

A restaurar a configuração do espelho


- **Utilização**:

```sh
x mirror pacman unset
```